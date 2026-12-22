# SauceDemo | Manual QA case study

**Project type:** Personal practice · **Test application:** [SauceDemo](https://www.saucedemo.com/) · **Focus:** Keyboard login

## What I wanted to verify

The login requirement I was working from didn't say what should happen when a user presses Enter. I wrote down the expected behavior for this practice exercise: with valid credentials, pressing Enter should submit the form and open the Products page.

## How I tested it

I started from the login page for each run and used the demo's valid credentials. I pressed Enter once with focus in Username and once with focus in Password. Testing both fields separately made it clear whether they behaved the same way.

## What I found

Both checks opened the Products page. I logged **two passes and no defect observed for those paths**. That result does not establish that the entire login flow or keyboard accessibility passed.

| Artifact | What it shows |
| --- | --- |
| [Test case matrix](test-cases.md) | The two executed checks and a short list of planned follow-up tests |
| [Execution summary](execution-summary.md) | Expected vs. actual behavior, results, and coverage limits |

The documents were assembled from a prior practice run, not from employer or client records.
