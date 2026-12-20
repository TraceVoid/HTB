# HTB – TreeCrypt

Information	Details
Platform	Hack The Box
Challenge	TreeCrypt
Category	Reverse Engineering
Architecture	x86-64
Language used	Python
Main techniques	Static Analysis, DFS, Cryptographic Analysis
Tools	file, strings, objdump, xxd, Python

The objective of this challenge is to reverse-engineer the licence validation mechanism, recover a valid licence key, and decrypt the original licence text containing the flag.

Rather than attacking the encryption algorithm directly, the approach focuses on understanding how the application derives its cryptographic key from user-controlled input.
2. Initial reconnaissance
The first step was to identify the executable format and determine which reverse-engineering techniques could be applied.
file treecrypt


Output:
treecrypt: ELF 64-bit LSB executable, x86-64,
version 1 (SYSV), statically linked, stripped

The binary presents the following characteristics:
- 64-bit ELF: compiled for Linux systems.
- Statically linked: library dependencies are embedded within the executable.
- Stripped: debugging symbols and original function names have been removed.
Since the executable is stripped, the analysis relies primarily on assembly instructions, embedded strings, memory addresses, and references to static data.
Extracting strings
The strings utility was used to identify interesting messages and cryptographic constants.
strings -a -t x treecrypt | grep -iE 'licence|expand'


Output:
7900e @@Licence key:
79021 Invalid licence key.
79036 Licence: %s
7c270 expand 32-byte k


The most interesting finding was the following constant:
expand 32-byte k


This constant is commonly associated with the ChaCha20 and Salsa20 encryption algorithms. Further inspection of the cryptographic operations indicates that the application implements ChaCha20.

At this point, the main hypothesis was that the supplied licence was being transformed into a cryptographic key used to decrypt an embedded ciphertext.
3. Static analysis
The executable was disassembled using objdump.
objdump -d -M intel treecrypt > disassembly.txt


After identifying the main routine, the relevant instructions were isolated.
objdump -d -M intel \
    --start-address=0x401740 \
    --stop-address=0x401cc8 treecrypt


The most relevant addresses were:
Address	Description
0x401740	Main function
0x401826	Licence processing routine
0x401880	Binary tree traversal
0x4018c0	Cryptographic processing
0x401c41	Decrypted text validation
0x47b1a0	Encrypted licence data
0x47b1e0	Binary tree data
0x47c270	Cryptographic constant

Analysing the licence processing routine
The following assembly instructions reveal how the application processes individual bits of the supplied licence.
shr    edx,0x3
and    ecx,0x7
movzx  edx,BYTE PTR [rsp+rdx*1+0x4]
sar    edx,cl
and    edx,0x1


These instructions extract a single bit from the user input.

The equivalent operation in Python would be:
bit = (licence[i // 8] >> (i % 8)) & 1



Another interesting instruction was found at the end of the traversal loop:
cmp    esi,0x60
jne    0x401880

Each bit of the licence determines which child node will be visited:
- Bit 0: traverse the left child.
- Bit 1: traverse the right child.
The following diagram illustrates the general behaviour of the traversal.
Conceptual representation of the binary tree, not its actual node values.
The application also performs XOR, rotation and arithmetic operations on the values stored within the visited nodes.
xor eax,0x5eed7ee5
rol eax,0x7
sub eax,0x61c88647


These operations are part of the key derivation mechanism.

The resulting key depends on the sequence of nodes visited during the traversal.
5. Extracting the tree structure
By analysing the memory access instructions, it was possible to determine that each node occupies eight bytes.

The equivalent C structure is:
struct Node {
    uint32_t value;
    uint16_t left;
    uint16_t right;
};


Binary tree node — 8 bytesValue
4 bytes
Left
2 bytes
Right
2 bytes

Offset 0x00Offset 0x08

The tree data is located between the following file offsets:
Start: 0x7b1e0
End:   0x7c270


The region can be inspected using xxd:
xxd -s 0x7b1e0 -l 4240 treecrypt

The initial branches are retrieved from an entry located at offset 0xf6c, relative to the beginning of the table.
Left branch:  251
Right branch: 466


With this information, the binary tree can be reconstructed using Python without executing or modifying the original application.
6. Identifying the weakness
The encryption algorithm itself is not the primary weakness.

Instead, the vulnerability resides in the structure used to derive the cryptographic key.

Although the application does not explicitly store the correct licence key, the embedded tree contains enough information to reconstruct it.

By exploring the tree, only one non-null path reaching a depth of 96 was identified.

Instead of brute-forcing every possible 12-byte licence, which would involve a theoretical search space of \(2^{96}\) combinations, it is possible to traverse the existing tree using Depth-First Search (DFS).

The search algorithm follows these steps:
1. Extract the binary tree from the executable.
2. Identify the initial branches.
3. Explore each possible path using a stack.
4. Discard paths that reach a null node.
5. Identify paths reaching a depth of 96.
6. Convert the resulting bit sequence into ASCII characters.
This significantly reduces the search space and avoids attacking ChaCha20 directly.
7. Developing the exploit
The following Python script automates the extraction of the binary tree and the recovery of the licence key.

solve.py
```python
#!/usr/bin/env python3

import struct

BINARY = "treecrypt"
OFFSET = 0x7b1e0
END = 0x7c270
DEPTH = 96

with open(BINARY, "rb") as f:
    binary = f.read()

# Extract the binary tree
nodes = [
    struct.unpack_from("<IHH", binary, offset)
    for offset in range(OFFSET, END, 8)
]

# Extract the initial branches
left, right = struct.unpack_from(
    "<HH", binary, OFFSET + 0xf6c
)

print(f"[+] Nodes extracted: {len(nodes)}")
print(f"[+] Root branches: {left}, {right}")
print("[*] Searching for valid licence key...")

# Initialize the DFS stack
stack = [
    (left, 0, 1),
    (right, 1, 1)
]

while stack:

    index, path, depth = stack.pop()

    # Discard invalid nodes
    if index == 0 or index >= len(nodes):
        continue

    # Check whether the required depth was reached
    if depth == DEPTH:

        key = path.to_bytes(12, "little")

        print(f"[+] Licence key: {key.decode()}")
        continue

    # Extract the current node
    value, child_left, child_right = nodes[index]

    # Explore the left branch (bit 0)
    if child_left:
        stack.append(
            (child_left, path, depth + 1)
        )

    # Explore the right branch (bit 1)
    if child_right:
        stack.append(
            (
                child_right,
                path | (1 << depth),
                depth + 1
            )
        )
```


Executing the exploit
python3 solve.py


Output:
[+] Nodes extracted: 530
[+] Root branches: 251, 466
[*] Searching for valid licence key...
[+] Licence key: d3pth_f1rst!


The script successfully recovers the original licence key without brute-forcing the entire input space.
8. Cryptographic analysis
During the analysis, the function located at 0x401e50 was identified as the ChaCha20 quarter-round operation.

The following rotation constants confirm this identification:
rol eax,0x10
rol eax,0xc
rol eax,0x8
rol eax,0x7


These correspond to the standard ChaCha20 rotation values:
Hexadecimal	Decimal
0x10	16
0x0c	12
0x08	8
0x07	7

The quarter-round operation can be represented as:
```python
a += b
d ^= a
d = ROTL(d, 16)

c += d
b ^= c
b = ROTL(b, 12)

a += b
d ^= a
d = ROTL(d, 8)

c += d
b ^= c
b = ROTL(b, 7)
```


Additionally, the following instruction was identified at address 0x401c41:
cmp DWORD PTR [rsp+0x30],0x7b425448


Since the executable uses little-endian byte ordering, the hexadecimal value corresponds to:
48 54 42 7b
 H  T  B  {


This confirms that the application validates the decrypted licence by checking whether it begins with the expected HTB flag prefix.

However, implementing the entire ChaCha20 decryption routine is unnecessary because the original executable already performs this operation when supplied with the correct licence key.
9. Flag retrieval
After recovering the valid licence key, the original executable was launched.
chmod +x treecrypt
./treecrypt


The recovered licence was provided as input.
Terminal

$ ./treecrypt

Licence key: d3pth_f1rst!

Alternatively, the entire process can be completed using:
echo 'd3pth_f1rst!' | ./treecrypt


Flag
HT{************************}


Successfully verified against the original executable.


10. Security implications
This challenge demonstrates that using a strong cryptographic algorithm does not necessarily guarantee the security of an application.

Although ChaCha20 is considered a secure encryption algorithm, the mechanism responsible for deriving its key exposes structural information that allows an attacker to reconstruct the valid input.

The main weaknesses identified were:
- Predictable key derivation based on a binary tree.
- Static storage of the complete tree structure.
- Recoverable licence through depth-first search.
- Lack of an external secret required for key reconstruction.
- Local availability of the decryption and validation mechanisms.
The solution does not exploit a cryptographic weakness in ChaCha20. Instead, it exploits the predictable structure of the application's key derivation mechanism.

11. Conclusion
TreeCrypt is an interesting reverse-engineering challenge that combines binary analysis, data structures, bitwise operations, and cryptography.

By analysing the executable and understanding how the licence input controls the traversal of a binary tree, it was possible to recover the original licence key using a depth-first search algorithm.

The challenge demonstrates the importance of analysing how cryptographic keys are generated and managed rather than focusing exclusively on the encryption algorithm itself.

Ultimately, the flag was recovered without modifying the binary, bypassing its validation mechanism, or performing an exhaustive brute-force attack against the cryptographic key.
