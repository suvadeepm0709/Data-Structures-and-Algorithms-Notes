# Hashing

**Q1**: What is a hash function ? 

**Solution**:

- **Hash Function:** A deterministic function that converts an input (**key**) into an integer within a fixed range `[0, x - 1]`

- Same key always produces the same hash value

- **Example : Simplified string hash function**

  1. Initialise `total = 0`.

  2. Iterate through each character:

     - Convert it to its alphabet position (`a = 1`, `b = 2`, etc.).
     - Multiply by its 1-based string position (`index + 1`).
     - Add the result to `total`

  3. Apply modulo `x` to restrict the result to `[0, x - 1]`

     ```math
     
     \text{hash} = total \bmod x
     
     ```

- **Example:** `"abc"` → \(1(1)+2(2)+3(3)=14\). If \(x=10\), hash = `4`.

Note ➡️ This is an illustrative, inefficient hash function, not a practical implementation.