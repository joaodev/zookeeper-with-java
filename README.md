# 🦁 Zookeeper with Java

A delightful command-line application that simulates a virtual zoo monitoring system. Watch various animals in their habitats through ASCII art camera feeds!

## 📖 Description

Zookeeper with Java is an interactive console application that allows you to explore different animal habitats in a virtual zoo. Each habitat features beautifully crafted ASCII art representations of the animals, making it a fun and engaging way to learn basic Java programming concepts.

The application demonstrates:
- Console I/O operations
- String handling with Java text blocks
- Array manipulation
- Loop control structures
- User input validation

## 🐾 Featured Animals

The zoo currently houses 6 different animals in their respective habitats:

1. **Camel** 🐪 - Catch our little camel sunbathing!
2. **Lion** 🦁 - Watch the king of the jungle roar!
3. **Deer** 🦌 - See Bambi looking for food!
4. **Goose** 🦆 - Observe a goose staring intently...
5. **Bat** 🦇 - Check in on our nocturnal friend!
6. **Rabbit** 🐰 - Watch our rabbit family grow!

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK) 15 or higher (required for text blocks feature)
- Maven (for building the project)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd zookeeper-with-java
```

2. Build the project using Maven:
```bash
mvn clean compile
```

### Running the Application

Execute the main class:
```bash
mvn exec:java -Dexec.mainClass="Main"
```

Or run the compiled class directly:
```bash
java -cp target/classes Main
```

## 🎮 How to Use

1. When prompted, enter a number (0-5) to view the corresponding animal habitat
2. Each number corresponds to a different animal:
   - `0` - Camel
   - `1` - Lion
   - `2` - Deer
   - `3` - Goose
   - `4` - Bat
   - `5` - Rabbit
3. Type `exit` to leave the zoo and close the application
4. Enjoy the ASCII art representations of each animal!

### Example Session

```
Please enter the number of the habitat you would like to view: 1

Switching on the camera in the lion habitat...
[ASCII art of a lion appears]
The lion is roaring!

Please enter the number of the habitat you would like to view: exit

See you later!
```

## 🛠️ Project Structure

```
zookeeper-with-java/
├── pom.xml                 # Maven configuration file
├── README.md              # This file
└── src/
    └── main/
        └── java/
            └── Main.java  # Main application class
```

## 🎓 Learning Objectives

This project is perfect for:
- Beginners learning Java fundamentals
- Understanding console-based user interaction
- Practicing with Java text blocks (multi-line strings)
- Working with arrays and control flow
- Building simple interactive applications

## 🤝 Contributing

Feel free to fork this project and add more animals, improve the ASCII art, or enhance the functionality! Some ideas:
- Add more animal habitats
- Implement a random animal feature
- Add feeding interactions
- Create animal facts and information
- Add sound effects or animations

## 📝 License

This project is open source and available for educational purposes.

## 🎨 Credits

ASCII art adapted from various sources for educational purposes.
