# MinhNH_PerformanceTest# MinhNH Performance Test (JMeter)

Performance test scripts for a nopCommerce demo store, built with Apache JMeter.

## Repository structure

| File | Description |
|---|---|
| `Exam_1.jmx` | Exam 1: 3 Thread Groups (index page, Desktops page, Clothing page) |
| `Exam_2.jmx` | Exam 2: 4 Thread Groups (Register, View product, Login + Add to cart, Login + Add to cart + Checkout) |
| `User_register.csv` | Test data for the Register group |
| `User_login.csv` | Test data for the Login + Add to cart group |
| `User_checkout.csv` | Test data for the Checkout group |

All CSV files are referenced by relative path, so keep them in the **same folder** as the `.jmx` files and open/run the scripts from that folder.

## Test scenarios

### Exam 1 (`Exam_1.jmx`, no CSV data needed)

| Thread Group | Users | Load |
|---|---|---|
| Access index page | 3 | loop 20 times |
| Access page 1 (Desktops) | 2 | loop 10 times |
| Access page 3 (Clothing) | 4 | run for 1 minute |

### Exam 2 (`Exam_2.jmx`, 15 minutes per group)

| Thread Group | Users | Flow |
|---|---|---|
| Register | 5 | Register a new account, then add a shipping address |
| View product | 10 | Open Books page, then view a random product (1 of 3) |
| Login + Add to cart | 3 | Log in, open Books page, view a product, add it to the cart |
| Login + Add to cart + Checkout | 2 | Same as above, then check out (about 12 checkouts per hour) |

- Think time: Uniform Random Timer, 5 to 20 seconds.
- Checkout frequency: a Throughput Controller (Total Executions, not per user) is set to `3`, which is about 3 checkouts in 15 minutes (about 12 per hour).

## Requirements

- Java 8 or later (tested with Java 21)
- Apache JMeter 5.6.3
- nopCommerce running at `http://localhost:5000`

## Preparing test data

1. `User_register.csv`: each row must use an email that does **not** exist yet in the store. After a run, those emails exist, so use new emails before running again (or reset the database).
2. `User_login.csv` and `User_checkout.csv`: each row must be an account that **already exists** in the store, with the matching password. The two files must not share accounts.
3. Column order:
   - `User_register.csv` and `User_checkout.csv`: `firstName,lastName,email,password,countryID,stateID,city,add1,zip,phone`
   - `User_login.csv`: the first four columns are `firstName,lastName,email,password`
4. The first line of each file is a header and is skipped.
5. When a file runs out of rows the thread stops (Recycle on EOF = `False`, Stop thread on EOF = `True`), so provide enough rows for the planned run time.

## How to run

Open a command prompt in the project folder (where the `.jmx` and `.csv` files are).

```
jmeter -n -t Exam_1.jmx -l result_exam1.jtl -e -o report_exam1
jmeter -n -t Exam_2.jmx -l result_exam2.jtl -e -o report_exam2
```

- Delete old `.jtl` files and the `report_*` folders before running again; JMeter will not write into a non-empty report folder.
- If `jmeter` is not on your PATH, use the full path to `jmeter.bat` inside the JMeter `bin` folder.
- Open `report_exam1/index.html` or `report_exam2/index.html` to see the HTML report.
- In the GUI, a **Summary Report** listener at Test Plan level shows combined results. View Results Tree and View Results in Table are disabled for load runs; enable one temporarily only when debugging a single request.

## Script design notes

- **HTTP Request Defaults:** Server Name = `localhost`, Port = `5000`, Protocol = `http`. Individual samplers do not repeat the host or port.
- **Add to cart:** the product id is extracted from the product page with a Regular Expression Extractor (variable `productId`) and used in the request path and in the quantity parameter name, so the product added to the cart matches the product that was viewed.
- **CSRF tokens:** each flow extracts `__RequestVerificationToken` from the preceding page and sends it with the form request.
- **Cookies:** HTTP Cookie Manager is used for session handling.

## Notes and limitations

- Checkout requests were recorded from a browser session. Values such as the billing address id and cart item quantity fields may need to be updated if checkout fails on a fresh database.
- Results depend on the machine and database, so compare runs only on the same environment.

## Test environment

| Item | Value |
|---|---|
| Application | nopCommerce 5.00.2, `http://localhost:5000` |
| Database | Microsoft SQL Server 2019 |
| RAM | 16 GB |
| OS | Windows 11 |
| JMeter | 5.6.3 |
| Java | 21 |
