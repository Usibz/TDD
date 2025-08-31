# Bank Account Management  

## Part One

# Question 1  

The error in the code is that in the `calculateBalance` function:  
Firstly, the transaction history is expected to be cleared at the start.  
Secondly, after calculating the balance for each transaction, that transaction should be added to the transaction history list, which does not happen.  

The reason this problem may not be noticed is that the code coverage is not 100%, meaning functions like `clearTransactionHistory` or `addTransaction` exist but are not tested, increasing the chance of errors.

# Question 2

To write a test that fails and shows the error, we can perform a series of transactions, then calculate the balance, and finally check whether those transactions exist in the history list.  

This test is implemented in the `testTransactionHistoryAfterCalculateBalance` function.  
Before fixing the code, the test would fail, as shown in the image below:  

<div align="center">
   <img src="ScreenShots/1.png" style="width:80%; height:auto;">  
</div>

Then, we fix the code so that in the `calculateBalance` function, firstly, the transaction history is cleared at the start to add new transactions, and secondly, each transaction is added to the history list after being processed:  

<div align="center">
   <img src="ScreenShots/2.png" style="width:80%; height:auto;">  
</div>

Now, with these changes, we expect the test to pass:  

<div align="center">
   <img src="ScreenShots/3.png" style="width:80%; height:auto;">  
</div>

# Question 3

Writing tests after the code can lead to the following problems:

1. Some scenarios or errors may be overlooked because the developer’s mind is focused on the current implementation rather than all possible cases.  
2. Designing comprehensive tests becomes harder, as existing code may not be easily testable and could require costly changes.  
3. Higher likelihood of discovering bugs late, leading to more time and cost to fix them.

## Part Two

By applying the same changes as in the previous section, we now uncomment the previously commented tests and run them again:  

<div align="center">
   <img src="ScreenShots/4.png" style="width:80%; height:auto;">  
</div>

As seen in the image, all 10 tests pass successfully.  

---
### **Question 4: How did writing tests before coding facilitate the development process compared to the previous method?**

Writing tests before implementing code significantly improved the development process and addressed the challenges we faced in Part One. This approach facilitated the work in several key ways:

1. **Transforming requirements into clear, measurable goals:**  
In the first method (coding before testing), we had a general idea of how `calculateBalance` should work but overlooked vital details like managing `transaction_history`.  
In the second (test-first) approach, we had to write a test defining the exact behavior before writing even a single line of code. The test defined:  
   - **Input:** A list of transactions.  
   - **Expected output:** Correct final balance.  
   - **Expected side effect:** The `transaction_history` list must **exactly** contain the processed transactions from this call only, not previous transactions.  

This converts ambiguous requirements into a clear **contract** that the code must follow. Therefore, the error caused by not clearing the history in Part One would never occur in this approach, as the test prevents it from the start.

2. **Designing highly testable code:**  
Writing tests first naturally encourages writing code that is easier to test. For example, to check `transaction_history` in the test, we needed to ensure the list is accessible from outside the `BankAccount` class.  
This mindset leads to a **cleaner and more modular architecture**. In contrast, coding first might make variables private and hard to access, requiring costly structural changes later (refactoring).

3. **Reducing debugging time and speeding up development:**  
In the first method, after writing the code and running it manually, encountering a bug required time to find its root cause.  
In TDD, the **feedback loop is very short**:  
   - **Red:** Write a small, specific test that fails.  
   - **Green:** Write minimal code to pass that test.  
   - **Refactor:** Clean and optimize the code while ensuring all tests still pass.  

This cycle identifies and fixes errors immediately, avoiding large unknown bugs at the end. This dramatically reduces debugging time and accelerates overall development.

---
### **Question 5: In your opinion, what are the advantages and disadvantages of test-driven development (TDD)?**

Based on the experience from this project, the following advantages and disadvantages of TDD can be noted:

#### **✅ Advantages:**

* **Higher quality and confidence:**  
The main benefit is the confidence that the code works correctly. When all 10 tests passed, we were sure that the main functions, including complex cases, worked exactly as expected.  
These tests act as a **safety net**, preventing unintended errors when adding new features or optimizing code.

* **Living and practical documentation:**  
Tests themselves serve as the best documentation. Anyone working with `BankAccount` can quickly understand functions, inputs, and outputs by reading the test files (`test_bank_account.py`).  
This documentation stays up-to-date because any mismatch with the main code will fail the tests.

* **Easier maintenance and scalability:**  
For example, adding fee calculation to `addTransaction` could affect `calculateBalance` in a traditional method. With TDD, after the change, simply running all tests ensures nothing else is broken.

#### **❌ Disadvantages:**

* **More upfront time:**  
Writing tests before code can be time-consuming, especially initially. For a simple function, test code may even outweigh the main code. This upfront cost can be significant for very small projects or quick prototypes.

* **Requires a shift in mindset:**  
Thinking "test-first" can be challenging for developers used to traditional methods. The "Red-Green-Refactor" cycle requires practice and may initially slow down work until it becomes habitual.

* **Brittle tests on requirement changes:**  
If project requirements change (e.g., the definition of "transaction"), not only must the main code be rewritten, but many existing tests must also be redesigned and rewritten, increasing rework.

* **Incomplete coverage of all error types:**  
TDD excels at detecting logic errors but does not necessarily prevent higher-level errors such as integration issues between modules or performance issues. It should be complemented with other types of testing.

