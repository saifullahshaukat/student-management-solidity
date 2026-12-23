# Student Management Smart Contract

A Solidity smart contract that stores student records (id, name, age, department).
It lets you add a new student, update an existing one, and read a student's data, and it rejects updates or reads for students that do not exist.

## Compile and deploy (Remix)

1. Open [Remix IDE](https://remix.ethereum.org) and create `StudentManagement.sol` with the code from this repository.
2. Open the **Solidity Compiler** tab and compile with solc 0.8.20 or newer.
3. Open **Deploy & Run Transactions**, choose the **Remix VM** environment and click **Deploy**.
4. Under **Deployed Contracts**, run:
   - `addStudent(1, "Ali Khan", 20, "Computer Science")`
   - `getStudent(1)`
   - `updateStudent(1, "Ali Khan", 21, "Software Engineering")`
   - `getStudent(1)`, which returns `1, Ali Khan, 21, Software Engineering`

## Screenshot

![Remix screenshot](screenshot.png)

### All screenshots

1. [Contract compiled](screenshots/1-compiled.png)
2. [`addStudent` and `getStudent`](screenshots/2-add-get.png)
3. [`updateStudent` and `getStudent`](screenshots/3-update-get.png)
