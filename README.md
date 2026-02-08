def int_to_twos_complement(n: int) -> str:
    """
    Converts an integer (positive or negative) to its two's complement
    binary representation and returns it as a string.
    """

    # Special case for zero
    if n == 0:
        return "00"

    # Determine the minimum number of bits needed (2, 4, 8, 16, 32, ...)
    bits = 2
    while True:
        # Range that can be represented with 'bits' in two's complement
        min_val = -(2 ** (bits - 1))
        max_val = (2 ** (bits - 1)) - 1

        if min_val <= n <= max_val:
            break
        bits *= 2

    if n >= 0:
        # Convert positive number directly to binary
        binary = bin(n)[2:]
        # Pad with leading zeros to match bit length
        return binary.zfill(bits)
    else:
        # Two's complement for negative numbers:
        # Add the number to 2^bits, then convert to binary
        twos_comp = (2 ** bits) + n
        return bin(twos_comp)[2:].zfill(bits)


# Example usage:
print(int_to_twos_complement(5))     # 00000101
print(int_to_twos_complement(-5))    # 11111011
print(int_to_twos_complement(127))   # 01111111
print(int_to_twos_complement(-128))  # 10000000
