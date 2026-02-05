# Hotel Management System 

A beginner-friendly Hotel Management System with clear, well-commented code. Perfect for understanding Java GUI programming and object-oriented concepts.

## 🎯 What This Program Does

This is a desktop application that helps manage a hotel. You can:
- Add and view hotel rooms
- Register guests
- Create bookings (connect guests with rooms)
- Check-in and check-out guests
- Generate bills

## 🚀 How to Run

### Method 1: Using Command Line
```bash
# Step 1: Compile the code
javac SimpleHotelSystem.java

# Step 2: Run the program
java SimpleHotelSystem
```

### Method 2: Using an IDE (NetBeans, Eclipse, IntelliJ)
1. Open your IDE
2. Create a new Java project
3. Copy the `SimpleHotelSystem.java` file into your project
4. Click the "Run" button

## 📚 Understanding the Code

### Main Components

1. **SimpleHotelSystem.java** - The main file containing everything
   - Creates the window and tabs
   - Handles all button clicks
   - Manages all the data

2. **Three Simple Classes:**
   - `Room` - Stores room information (number, type, price)
   - `Guest` - Stores guest information (name, email, phone)
   - `Booking` - Links a guest with a room

### Code Structure (Easy to Follow!)

```
SimpleHotelSystem
│
├── Data Storage (ArrayLists)
│   ├── roomList - stores all rooms
│   ├── guestList - stores all guests
│   └── bookingList - stores all bookings
│
├── 5 Tabs (Different screens)
│   ├── Home Tab - Shows statistics
│   ├── Rooms Tab - Manage rooms
│   ├── Guests Tab - Manage guests
│   ├── Bookings Tab - Make bookings
│   └── Billing Tab - Generate bills
│
└── Helper Methods
    ├── findGuestById() - Search for a guest
    ├── findRoomByNumber() - Search for a room
    └── generateBill() - Create invoice
```

## 💡 How the Code Works (Step by Step)

### Example: Creating a New Booking

1. **User clicks "New Booking" button**
2. **Program asks for Guest ID**
3. **Program searches the guestList** using `findGuestById()`
4. **Program shows available rooms**
5. **User selects a room**
6. **User enters check-in and check-out dates**
7. **Program calculates total cost** (nights × price per night)
8. **Program creates a new Booking object**
9. **Booking is added to bookingList**
10. **Table updates to show new booking**

### Example: How Data is Stored

```java
// Creating a room - very simple!
Room room = new Room("101", "Single", 50.0);
roomList.add(room);  // Add to our list

// Creating a guest
Guest guest = new Guest("John Doe", "john@email.com", "555-1234");
guestList.add(guest);  // Add to our list

// Creating a booking (links guest + room)
Booking booking = new Booking(guest, room, "01/01/2024", "03/01/2024", 100.0);
bookingList.add(booking);  // Add to our list
```

## 🎨 Features Explained

### 1. Home Tab
Shows quick statistics:
- How many total rooms
- How many rooms are available
- Number of registered guests
- Number of bookings made

### 2. Rooms Tab
- **Add Room**: Create a new room with number, type, and price
- **View Rooms**: See all rooms in a table
- **Room Status**: Shows if room is available or occupied

### 3. Guests Tab
- **Add Guest**: Register a new guest
- **View Guests**: See all guests with their details
- **Auto ID**: Each guest gets a unique ID automatically (G1000, G1001, etc.)

### 4. Bookings Tab
- **New Booking**: Connect a guest with a room
- **Check-In**: Mark when guest arrives
- **Check-Out**: Mark when guest leaves (makes room available again)
- **View All**: See all bookings in a table

### 5. Billing Tab
- **Generate Bill**: Create a detailed invoice for any booking
- Shows guest info, room info, dates, and total cost

## 🔧 Key Programming Concepts Used

### 1. ArrayList (Easy Data Storage)
```java
ArrayList<Room> roomList = new ArrayList<>();
roomList.add(room);        // Add item
roomList.get(0);          // Get first item
roomList.size();          // Count items
```

### 2. Classes and Objects
```java
// Class = Blueprint
class Room {
    String roomNumber;
    double price;
}

// Object = Actual thing
Room myRoom = new Room("101", "Single", 50.0);
```

### 3. GUI Components
- **JFrame** = The main window
- **JTabbedPane** = Tabs at the top
- **JTable** = Table to show data
- **JButton** = Clickable button
- **JTextField** = Text input box

### 4. Event Handling (Button Clicks)
```java
button.addActionListener(e -> {
    // Code runs when button is clicked
});
```

## 📖 Sample Test Cases

### Test 1: Add a New Room
1. Go to "Rooms" tab
2. Click "Add New Room"
3. Enter: Room No = "104", Type = "Single", Price = "60"
4. Click OK
5. **Result**: New room appears in the table

### Test 2: Register a Guest
1. Go to "Guests" tab
2. Click "Add New Guest"
3. Enter: Name = "Alice Brown", Email = "alice@email.com", Phone = "555-9999"
4. Click OK
5. **Result**: Guest added with auto-generated ID (like G1002)

### Test 3: Make a Booking
1. Go to "Bookings" tab
2. Click "New Booking"
3. Enter Guest ID: G1000
4. Select a room (e.g., 101 - Single)
5. Enter dates and number of nights
6. Click OK
7. **Result**: Booking created, room becomes occupied

### Test 4: Generate Bill
1. Go to "Billing" tab
2. Enter a Booking ID (e.g., B5000)
3. Click "Generate Bill"
4. **Result**: Detailed invoice appears

## 🎓 Learning Points for Your Resume

When you present this project, highlight:

1. **Object-Oriented Programming**
   - Created three classes (Room, Guest, Booking)
   - Used objects to represent real-world entities

2. **GUI Development**
   - Built a multi-tab interface using Java Swing
   - Implemented event handling for user interactions

3. **Data Management**
   - Used ArrayLists to store and manage data
   - Implemented search and filter functions

4. **Problem Solving**
   - Linked different entities (guests, rooms, bookings)
   - Calculated pricing automatically
   - Managed room availability status

## 📝 Comments in the Code

The code has lots of comments to help you understand:
- `//` = Single line comment
- `/* */` = Multi-line comment
- Every method has a comment explaining what it does

## 🔍 Where to Look in the Code

- **Want to see how tables work?** Look at `createRoomsTab()` method
- **Want to understand button actions?** Look at `addActionListener()` calls
- **Want to see data storage?** Look at the ArrayList declarations at the top
- **Want to understand classes?** Look at `Room`, `Guest`, and `Booking` classes at the bottom

## ⚡ Quick Reference

| Feature | Method Name | Line Area |
|---------|-------------|-----------|
| Add Room | addNewRoom() | Rooms section |
| Add Guest | addNewGuest() | Guests section |
| Create Booking | createNewBooking() | Bookings section |
| Generate Bill | generateBill() | Billing section |
| Find Guest | findGuestById() | Helper methods |

## 💪 Extending the Project

Want to add more features? Try:
1. Add a "Delete" button to remove bookings
2. Add a search feature for guests by name
3. Add different room categories
4. Calculate tax on bills
5. Add a print button for bills

## ❓ Common Questions

**Q: Why use ArrayList instead of regular arrays?**
A: ArrayLists can grow automatically - you don't need to specify size.

**Q: What is SwingUtilities.invokeLater()?**
A: It makes sure the GUI runs on the correct thread (standard practice).

**Q: Why are some variables static?**
A: Static variables (like counter) are shared by all objects - perfect for generating unique IDs.

**Q: What does "this" mean?**
A: "this" refers to the current object - helps avoid naming conflicts.

## 📧 Tips for Presentation

When presenting to professors or in interviews:
1. Explain the flow: User clicks → Event handler → Update data → Refresh display
2. Show the object relationships: Guest + Room = Booking
3. Demonstrate a complete workflow (Add guest → Book room → Generate bill)
4. Highlight the code organization and comments

## ✅ Project Checklist

- ✅ Code compiles without errors
- ✅ All buttons work
- ✅ Data displays in tables correctly
- ✅ Bills generate properly
- ✅ Code is well-commented
- ✅ Easy to understand and modify

---

**Remember**: The best code is code that others can understand! This project prioritizes clarity over complexity.
