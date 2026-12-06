# barrel-wise
My oil beginner investment website — how to invest in oil.

---

## Step 1: How the Internet Works (Network Tab)
<img width="3024" height="4032" alt="IMG_6376 (1)" src="https://github.com/user-attachments/assets/58b2e16e-dc43-407e-ab7a-1b6597284dd9" />


**What I learned:** Watching the Network tab live showed me that loading a single webpage triggers dozens of separate requests (for HTML, CSS, JavaScript, and images) rather than downloading everything as one file.

---

## Step 4: Prompt Engineering

**Code snippet tested:**
```javascript
function calculateOilProfit(barrels, buyPrice, currentPrice) {
  const totalCost = barrels * buyPrice;
  const currentValue = barrels * currentPrice;
  const netProfit = currentValue - totalCost;
  return netProfit.toFixed(2);
}
```

1. **Prompt 1:** *"Explain this code."*
   * **How the explanation changed:** Gave a short, technical summary using terms like "parameters" and "formatted as a string," which felt abstract for a beginner.
2. **Prompt 2:** *"Explain this JavaScript function line by line in plain English for someone who has never coded before."*
   * **How the explanation changed:** Telling the AI my experience level made it break down every line in plain English without jargon, making the math immediately clear.
3. **Prompt 3:** *"Explain what this function does using an example with 10 barrels, and tell me what could go wrong if someone enters bad data."*
   * **How the explanation changed:** Asking for a real example and potential errors made the AI walk through actual numbers ($70 buy price vs. $80 current price) and point out that entering text instead of numbers causes `NaN`.

**Takeaway:** Vague prompts produce generic summaries, while adding context (like skill level, concrete examples, or edge cases) produces clearer explanations and catches bugs.

---

## Step 5: Critically Reading AI-Generated Code

**Line-by-line review of `calculateOilProfit`:**
* **Line 1:** Declares the function and accepts three inputs: `barrels`, `buyPrice`, and `currentPrice`.
* **Line 2:** Multiplies `barrels` by `buyPrice` to calculate `totalCost`.
* **Line 3:** Multiplies `barrels` by `currentPrice` to calculate `currentValue`.
* **Line 4:** Subtracts `totalCost` from `currentValue` to get `netProfit`.
* **Line 5:** Formats `netProfit` to 2 decimal places and returns the result.

* **One thing I understood clearly:** Lines 2–4 use straightforward multiplication and subtraction (`currentValue - totalCost`) to find the profit or loss on the oil barrels.
* **One thing I had to research before trusting it:** I looked up `.toFixed(2)` on Line 5 and learned that while it rounds to 2 decimal places, it actually returns a **text string** rather than a number—meaning I would need to convert it back to a number before doing any further math with it.
