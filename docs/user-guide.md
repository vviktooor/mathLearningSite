<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/user-guide.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# User guide: mathLearningSite

Author: WR · [Back to README](../README.md)

## Roles and access

- **Pupil**: uses the page without an account; enters first name, last name and class only when saving a test.
- **Teacher**: reads saved results directly from the `results` table; there is no admin panel.

## Step-by-step scenarios

**Practice**
1. Pick an operation: **Addition**, **Subtraction**, **Multiplication** or **Division**.
2. Choose **Practice**, type the result in **Your answer** and click **Check**.
3. The page says *Correct, well done!* or shows the right answer; a new question follows.

**Test**
1. Pick an operation and choose **Test**.
2. Answer 10 questions (*Question N of 10*).
3. After the last one fill in **First name**, **Last name**, **Class** and click **Save result**.
4. *Result saved. Thank you!* confirms the save; **Start again** begins a new test.

Language: the page follows the browser language; switch with EN/PL in the header or `?lang=pl`.

## Errors and FAQ

- *Type a number first.*: the answer field is empty.
- *The result could not be saved…*: a field is empty or longer than 60 characters, or the database is unreachable.
- **Are results ever negative or fractions?** No: subtraction never goes below zero and division always has a whole result.

---

This document is updated with each release.
