# 🎨 JavaFX Paint Studio

An interactive desktop drawing application built with Java, JavaFX, and Scene Builder.
Create shapes, add colors, insert text, and animate your drawings — all in one tool.

## 🎯 What It Does

- **Shape Drawing** — draw rectangles, circles, lines and more with a single click
- **Color Fill** — choose any color and apply it to any shape instantly
- **Text Tool** — add custom text anywhere on the canvas
- **Animation** — animate shapes with movement and transitions
- **Interactive Canvas** — click and drag to create and resize shapes

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| UI Framework | JavaFX |
| UI Design Tool | Scene Builder |
| Build Tool | Maven |

## 🏗️ Why These Technologies

**Java** is the core programming language — strongly typed,
object-oriented, and the primary language used at companies
like Salesforce, Google, and Amazon.

**JavaFX** is Java's modern UI framework for building desktop
applications. It provides built-in support for shapes, colors,
animations, and event handling — making it perfect for a
drawing tool.

**Scene Builder** is a drag-and-drop visual layout tool that
generates FXML files — the XML-based UI layout format used
by JavaFX. It separates UI design from application logic,
following the MVC (Model-View-Controller) pattern.

## 🚀 Getting Started

### Prerequisites
- Java 21
- JavaFX SDK
- Scene Builder (optional — for editing the UI layout)
- IntelliJ IDEA or any Java IDE

### Run the Application
```bash
git clone https://github.com/Djidjoho17/javafx-paint-studio.git
cd javafx-paint-studio
./mvnw javafx:run
```

## 🎨 Features In Detail

### Shape Tools
Select from multiple shape types and draw them directly
on the canvas by clicking and dragging. Each shape is
an independent object that can be moved and resized.

### Color System
A color picker lets you choose any color from the full
spectrum. Apply colors to shape fills and borders
independently.

### Text Tool
Click anywhere on the canvas to place a text element.
Customize the font size and content directly on screen.

### Animation Engine
Built using JavaFX's animation API including Timeline
and TranslateTransition — shapes can move, fade, rotate,
and scale with smooth frame-by-frame rendering.

## 📐 Architecture

The app follows the MVC pattern:

- **Model** — shape objects (Rectangle, Circle, Text)
  storing position, size, and color properties
- **View** — FXML layouts designed in Scene Builder
  defining the canvas and toolbar UI
- **Controller** — Java classes handling user input,
  shape creation, color selection, and animation logic

## 🎓 Skills Demonstrated

- Object-oriented programming with Java
- Event-driven UI development with JavaFX
- MVC architecture pattern
- Animation and graphics programming
- UI design with Scene Builder and FXML
