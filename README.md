# 🧭 JSONPath Lab – Querying JSON with `jpath`

In this lab, I practiced extracting specific values and objects from JSON files using **JSONPath** via the `jpath` CLI. I built queries for nested dictionaries, arrays, index selection, and conditional targeting, then saved each working command to `/root/answerN.sh`.

---

## 📋 Lab Overview

**Goal:**

* Understand JSONPath syntax for selecting keys, nested objects, and array items
* Use `jpath` to query JSON from the terminal
* Save verified commands into executable `.sh` files

**Learning Outcomes:**

* Use root `$` and dot notation (e.g., `$.bus.price`)
* Select array items by index (e.g., `$.car.wheels[2]`) and by multiple indices (e.g., `$[0,3]`)
* Extract full objects vs. single fields as required by the task
* Echo complete, working commands into `/root/answerN.sh`

---

## 🛠 Step-by-Step Journey

> Throughout, I verified with `cat qN.json | jpath '<JSONPath>'` and, if correct, wrote the **entire** command into `/root/answerN.sh`.

### Q1 – Extract a simple property

**Expected:** `["value1"]`
**Command:**

```bash
cat q1.json | jpath '$.property1'
```

**Save:**

```bash
echo "cat q1.json | jpath '$.property1'" > /root/answer1.sh
```

---

### Q2 – Extract an object by key

**Expected:** `{ "color": "white", "price": 120000 }`
**Command:**

```bash
cat q2.json | jpath '$.bus'
```

**Save:**

```bash
echo "cat q2.json | jpath '$.bus'" > /root/answer2.sh
```

---

### Q3 – Extract a nested number

**Expected:** `120000`
**Command:**

```bash
cat q3.json | jpath '$.bus.price'
```

**Save:**

```bash
echo "cat q3.json | jpath '$.bus.price'" > /root/answer3.sh
```

---

### Q4 – Nested path through multiple objects

**Expected:** `20000`
**Command:**

```bash
cat q4.json | jpath '$.vehicles.car.price'
```

**Save:**

```bash
echo "cat q4.json | jpath '$.vehicles.car.price'" > /root/answer4.sh
```

---

### Q5 – Extract an array of wheel objects

**Expected:** an array of 4 wheel objects with `model` + `location`
**Command:**

```bash
cat q5.json | jpath '$.car.wheels'
```

**Save:**

```bash
echo "cat q5.json | jpath '$.car.wheels'" > /root/answer5.sh
```

---

### Q6 – Select a single wheel by index

**Expected:** the 3rd wheel object (index `2`), e.g., location `rear right`
**Command:**

```bash
cat q6.json | jpath '$.car.wheels[2]'
```

**Save:**

```bash
echo "cat q6.json | jpath '$.car.wheels[2]'" > /root/answer6.sh
```

---

### Q7 – Select a field from a specific wheel

**Expected:** that wheel’s `model` value
**Command:**

```bash
cat q7.json | jpath '$.car.wheels[2].model'
```

**Save:**

```bash
echo "cat q7.json | jpath '$.car.wheels[2].model'" > /root/answer7.sh
```

---

### Q8 – Get an employee’s payslips array

**Expected:** the `payslips` array of `{month, amount}`
**Command:**

```bash
cat q8.json | jpath '$.employee.payslips'
```

**Save:**

```bash
echo "cat q8.json | jpath '$.employee.payslips'" > /root/answer8.sh
```

---

### Q9 – Get a specific payslip object (3rd item)

**Expected:** `{ "month": "August", "amount": 3400 }`
**Command:**

```bash
cat q9.json | jpath '$.employee.payslips[2]'
```

**Save:**

```bash
echo "cat q9.json | jpath '$.employee.payslips[2]'" > /root/answer9.sh
```

---

### Q10 – Get the `amount` from that payslip

**Expected:** `3400`
**Command:**

```bash
cat q10.json | jpath '$.employee.payslips[2].amount'
```

**Save:**

```bash
echo "cat q10.json | jpath '$.employee.payslips[2].amount'" > /root/answer10.sh
```

---

### Q11 – Locate a laureate entry by position (deep nested)

**Expected:** fields for the laureate with ID `914` (Malala Yousafzai)

> Using the actual file’s structure and key names (e.g., `laureates`), I navigated by array positions as observed.
> **Command (based on the file keys as seen):**

```bash
cat q11.json | jpath '$.prizes[5].laureates[1]'
```

> In the transcript the key was spelled `lorets`; I used the **actual key name in the file**.
> **Save:**

```bash
echo "cat q11.json | jpath '$.prizes[5].laureates[1]'" > /root/answer11.sh
```

---

### Q12 – Root is an array: get the first element

**Expected:** `"car"`
**Command:**

```bash
cat q12.json | jpath '$[0]'
```

**Save:**

```bash
echo "cat q12.json | jpath '$[0]'" > /root/answer12.sh
```

---

### Q13 – Select multiple indices from a root array

**Expected:** `["car","bike"]` (indices `0` and `3`)
**Command:**

```bash
cat q13.json | jpath '$[0,3]'
```

**Save:**

```bash
echo "cat q13.json | jpath '$[0,3]'" > /root/answer13.sh
```

---

## 🏁 End of Lab

### ✅ Key Commands Summary

| Task                    | Command                                                       |
| ----------------------- | ------------------------------------------------------------- |
| Show file               | `cat qN.json`                                                 |
| Run JSONPath            | `cat qN.json \| jpath '<jsonpath>'`                           |
| Save working command    | `echo "cat qN.json \| jpath '<jsonpath>'" > /root/answerN.sh` |
| Select nested key       | `$.bus.price`                                                 |
| Select array index      | `$.car.wheels[2]`                                             |
| Select multiple indices | `$[0,3]`                                                      |

---

### 💡 Notes / Tips

* Use **single quotes** around the JSONPath to avoid shell expansion: `jpath '$.employee.payslips'`.
* When echoing the full command into a file, wrap the whole thing in **double quotes**:
  `echo "cat q9.json | jpath '$.employee.payslips[2]'" > /root/answer9.sh`
* Root selector is `$`. Use dot notation for objects and `[index]` for arrays.
* To return an **entire object**, stop at the object path (e.g., `$.bus`). To return a **field**, continue to the leaf key (e.g., `$.bus.price`).
* If keys differ (e.g., `laureates` vs. `lorets`), always **match the actual key** in the file.

---

### ✅ References

* JSONPath Syntax Cheat Sheet (Jayway style)
* CLI parsing patterns with pipes and quotes (Bash basics)
* Sample JSON structures for arrays vs objects
