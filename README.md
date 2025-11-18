![img](assets/banner.jpg)

<img src='assets/logo.jpg' style='zoom: 200%;' align=left /><font 
size='15'><b>Hidden Digits</b></font>

17<sup>th</sup> November 2025  
Prepared By: Aryan  
Challenge Author(s): Aryan  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Difficulty: <font color=orange>Medium</font>  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Classification: Official

---

## Synopsis

**Hidden Digits** is a medium-difficulty steganography challenge focused on extracting hidden text encoded as decimal ASCII values.
You are provided with a normal-looking JPEG image, but embedded within the file is an encoded numeric sequence that must be decoded to obtain the final flag.

The challenge tests basic stego techniques, pattern recognition, and understanding of ASCII encoding schemes.
Your task is to extract the hidden data, decode the numbers, and reconstruct the flag.

---

## Skills Required

* Basic steganography inspection
* Extracting hidden data using terminal tools
* Understanding of ASCII decimal encoding
* Ability to convert encoded values into readable plaintext

---

## Skills Learned

* Detecting embedded data inside JPEG files
* Converting decimal sequences to ASCII
* Recognizing encoded patterns in steganography challenges
* Following a structured decoding workflow

---

## Provided Files

```
mona.jpg — A regular JPEG image containing a hidden decimal-encoded message
```

---

## Solution Walkthrough

### Step 1: Inspecting the Image for Hidden Data

Start by examining the image using the classic `strings` command:

```
strings mona.jpg
```

JPEG files generally contain minimal readable text, so anything unusual is worth investigating.

In this case, the output reveals a suspicious sequence:

```
104:97:99:107:99:117:98:101:115:123:88:57:102:50:84:95:114:51:118:65:55:81:112:90:49:95:109:48:114:80:104:51:100:66:121:66:105:116:53:125
```

This clearly resembles **ASCII decimal values** separated by colons.

---

### Step 2: Recognizing and Decoding the Decimal Encoding

A quick analysis shows that each number represents an ASCII character.
To decode, simply convert each decimal value to its corresponding character.

You can use CyberChef or any Decimal → Text converter.

**Input:**

```
104:97:99:107:99:117:98:101:115:123:88:57:102:50:84:95:114:51:118:65:55:81:112:90:49:95:109:48:114:80:104:51:100:66:121:66:105:116:53:125
```

**Output:**

```
hackcubes{X9f2T_r3vA7QpZ1_m0rPh3dByBit5}
```

The hidden message has now been fully decoded.

---

### Step 3: Final Flag

The resulting decoded text is already in the correct CTF flag format:

```
hackcubes{X9f2T_r3vA7QpZ1_m0rPh3dByBit5}
```

---

## Summary

This challenge demonstrates how simple numeric encoding can be embedded within an image file to hide secrets.
The solution process involved:

1. Extracting hidden data using `strings`
2. Recognizing a decimal ASCII encoding pattern
3. Converting decimal values into readable text
4. Retrieving the final flag

A straightforward yet insightful steganography puzzle combining forensic inspection and basic encoding knowledge.

---

## Flag

```
hackcubes{X9f2T_r3vA7QpZ1_m0rPh3dByBit5}
```

---

## Tools Used

* **strings (Linux)** Extracting hidden text from the image
* **CyberChef** Decimal-to-ASCII conversion
* **ASCII Table** Validation of character codes


