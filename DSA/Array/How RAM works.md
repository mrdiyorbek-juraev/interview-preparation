1. [https://youtu.be/64oGIqmpzO0?si=j6GZAKxWMif-VYWF]()
2. https://youtu.be/7dS92ADkezk?si=d2mfI-aBwS0P3LQw
3. https://youtu.be/7dS92ADkezk?si=d2mfI-aBwS0P3LQw

## Understanding Arrays and Memory

Before learning arrays, it's important to understand **data structures**.

A **data structure** is a way of organizing and storing data efficiently in **Random Access Memory (RAM)** so that the CPU can access and manipulate it effectively.

Computers do not understand numbers or characters directly—they only understand **binary (0s and 1s)**. Every value stored in memory is ultimately represented as a sequence of bits.

- **1 byte = 8 bits**
- Modern computers typically have several gigabytes (GB) of RAM (e.g., 8 GB = approximately 8 billion bytes).

For example, if each integer occupies one byte:

| Decimal | Binary |
|---------:|:------:|
| 1 | `00000001` |
| 3 | `00000011` |
| 5 | `00000101` |

In reality, most programming languages store an integer using **4 bytes (32 bits)**.

### How Arrays Are Stored

An **array** is an ordered collection of elements stored in **contiguous (adjacent)** memory locations.

When an array like `[1, 3, 5]` is placed into RAM:

- Each element occupies a fixed amount of memory (e.g., 4 bytes for an integer).
- Every element is assigned a unique **memory address**.
- The addresses are sequential because the elements are stored one after another without gaps.

![[Pasted image 20260706191636.png]]

> Each integer occupies 4 bytes of space, hence the addresses are 4 bytes apart.

Instead of integers, we could also store characters in an array.

![[Pasted image 20260706191723.png]]

> Each character occupies 1 byte of space, hence the addresses are 1 byte apart.

the size or the type of data we store doesn't really matter, as long as the address is incremented relative to the size of the data type. Most of the time this knowledge is abstracted away from us as developers, but it is relevant to understand many algorithms and data structures. It is also extremely important in system design.

## Closing Notes

Although this chapter is mostly theory, the remainder of this course will focus on practical concepts. The next two chapters dive into array operations, their efficiency and usage.