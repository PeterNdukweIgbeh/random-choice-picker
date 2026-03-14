# Random Choice Picker

A simple web application that randomly selects one option from a list of choices entered by the user. This project is built using **HTML**, **CSS**, and **JavaScript**.

## 📌 Features

* Enter multiple choices separated by commas.
* Displays each choice as a tag.
* Press **Enter** to start the random selection.
* Animated highlighting effect before the final choice is picked.
* Clean and responsive user interface.

## 🚀 Demo

Type choices such as:

Pizza, Burger, Shawarma, Rice, Pasta

Then press **Enter** to randomly pick one.

## 🛠️ Technologies Used

* HTML5
* CSS3
* Vanilla JavaScript
* Google Fonts (Muli)

## 📂 Project Structure

```
random-choice-picker
│
├── index.html     # Main HTML file
├── style.css      # Styling for the app
├── main.js        # Application logic
└── README.md      # Project documentation
```

## ⚙️ How It Works

1. The user enters choices separated by commas in the textarea.
2. JavaScript splits the input using `,` and converts each item into a visual tag.
3. When the **Enter** key is pressed:

   * A random tag is repeatedly highlighted.
   * After a short animation, a final tag remains highlighted as the selected choice.

## 📜 Key Functions

### `createTags(input)`

* Splits the input by commas
* Removes empty values
* Displays each option as a tag

### `randomSelect()`

* Creates a flashing highlight animation
* Randomly selects the final tag

### `pickRandomTag()`

* Selects a random tag from the available list

### `highlightTag(tag)`

* Adds the highlight style to the tag

### `unHighlightTag(tag)`

* Removes the highlight style from the tag

## ▶️ Running the Project

1. Download or clone the repository:

```
git clone https://github.com/PeterNdukweIgbeh/random-choice-picker.git
```

2. Open the project folder.

3. Run the app by opening:

```
index.html
```

in your browser.

## 💡 Example Use Cases

* Deciding what to eat
* Choosing random tasks
* Picking winners
* Classroom activities
* Game decision tools

## 📈 Future Improvements

* Add mobile responsiveness
* Add sound effects during selection
* Allow custom animation speed
* Add a reset button

## 👨‍💻 Author

Developed by **Peter Ndukwe Igbeh**

## 📄 License

This project is open source and available under the **MIT License**.
"# random-choice-picker" 
