# simple-Python-implementation-of-a-File-Zipper-Compressor-using-Huffman-Coding
It is a simple Python implementation of a File Zipper / Compressor using Huffman Coding. It follows exactly the concepts you mentioned:  Greedy Algorithm → always combine the two lowest frequencies  Binary Tree → Huffman Tree  Priority Queue / Min Heap → used to select smallest frequencies
import heapq
from collections import Counter

# Node of Huffman Tree
class Node:
    def __init__(self, char, freq):
        self.char = char
        self.freq = freq
        self.left = None
        self.right = None

    # comparison for heap
    def __lt__(self, other):
        return self.freq < other.freq


# Build Huffman Tree
def build_huffman_tree(text):
    frequency = Counter(text)

    heap = []
    for char, freq in frequency.items():
        heapq.heappush(heap, Node(char, freq))

    while len(heap) > 1:
        left = heapq.heappop(heap)
        right = heapq.heappop(heap)

        merged = Node(None, left.freq + right.freq)
        merged.left = left
        merged.right = right

        heapq.heappush(heap, merged)

    return heap[0]


# Generate Huffman Codes
def generate_codes(root, current_code="", codes={}):
    if root is None:
        return

    if root.char is not None:
        codes[root.char] = current_code

    generate_codes(root.left, current_code + "0", codes)
    generate_codes(root.right, current_code + "1", codes)

    return codes


# Compress text
def compress(text, codes):
    encoded_text = ""
    for char in text:
        encoded_text += codes[char]
    return encoded_text


# Decompress text
def decompress(encoded_text, root):
    decoded_text = ""
    current = root

    for bit in encoded_text:
        if bit == "0":
            current = current.left
        else:
            current = current.right

        if current.char is not None:
            decoded_text += current.char
            current = root

    return decoded_text


# Main Program
text = input("Enter text to compress: ")

# Build tree
root = build_huffman_tree(text)

# Generate codes
codes = generate_codes(root)

print("\nHuffman Codes:")
for char, code in codes.items():
    print(f"{char}: {code}")

# Compress
encoded = compress(text, codes)
print("\nCompressed Binary:", encoded)

# Decompress
decoded = decompress(encoded, root)
print("\nDecompressed Text:", decoded)

