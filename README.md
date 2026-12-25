# 🚗 Parking Lot Management System in C

## 📌 Project Description

The **Parking Lot Management System** is a console-based application developed using the C programming language. It is designed to manage vehicle parking operations efficiently using data structures such as **Structures, Linked Lists, and Queues**.

The system supports three types of vehicles: Bikes, Cars, and Trucks. It provides vehicle entry and exit management, automatic parking slot allocation, waiting queue management, parking fee calculation, and real-time parking status display.

The project demonstrates the practical implementation of Data Structures and Memory Management in C.

## ✨ Features

- **Vehicle Entry:** Register vehicles using their unique number plates.
- **Vehicle Classification:** Supports Bikes, Cars, and Trucks.
- **Automatic Slot Allocation:** Assigns available parking slots based on vehicle category.
- **Waiting Queue:** Uses a FIFO-based linked list queue when parking slots are full.
- **Unique Ticket Generation:** Generates a unique parking ticket ID for every parked vehicle.
- **Vehicle Exit:** Allows vehicles to exit using their ticket ID.
- **Automatic Billing:** Calculates parking charges based on parking duration.
- **Parking Status:** Displays occupied slots, available slots, and waiting vehicles.
- **Automatic Queue Allocation:** Assigns newly available slots to waiting vehicles of the matching category.
- **Input Validation:** Handles invalid inputs and duplicate vehicle registrations.
- **Dynamic Memory Management:** Uses `malloc()` and `free()` for efficient memory allocation and deallocation.

## 🅿️ Parking Slot Allocation

The system contains a total of **10 parking slots**.

| Vehicle Type | Number of Slots | Hourly Rate |
|---|---:|---:|
| Bike | 4 | $2.00 |
| Car | 4 | $5.00 |
| Truck | 2 | $10.00 |

*Note: Parking charges are rounded up to the next full hour, with a minimum charge of one hour.*

## 🛠️ Technologies Used

- **Programming Language:** C
- **Concepts:** Data Structures and Algorithms
- **Data Structures:** Structures, Arrays, Linked Lists, FIFO Queue
- **Memory Management:** Dynamic Memory Allocation
- **Libraries:** stdio.h, stdlib.h, string.h, time.h, limits.h, ctype.h

## ⚙️ How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/parking-lot-management-system.git
```

### 2. Navigate to the Project Directory

```bash
cd parking-lot-management-system
```

### 3. Compile the C Program

Using GCC:

```bash
gcc main.c -o parking
```

### 4. Run the Application

**Windows:**
```bash
parking.exe
```

**Linux / macOS:**
```bash
./parking
```

## 📋 Main Menu

The application provides the following menu options:

1. Vehicle Entry
2. Vehicle Exit
3. Display Parking Status
4. Exit Program

## 🎯 Learning Outcomes

Through this project, the following concepts are demonstrated:

- Implementation of Linked Lists and Queues.
- Understanding FIFO (First In, First Out) operations.
- Working with structures and enumerations in C.
- Dynamic memory allocation and deallocation.
- Handling date and time using the C time library.
- Input validation and error handling.
- Implementing real-world parking management logic.

## 🚀 Future Enhancements

- Store parking records permanently using file handling.
- Generate daily and monthly parking reports.
- Add an administrator login system.
- Display total parking revenue.
- Develop a graphical user interface (GUI).

## 👨‍💻 Author

**Your Name**

---

⭐ If you find this project useful, consider giving the repository a star!
