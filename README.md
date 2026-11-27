::: {align="center"}
# 📸 Student Photo Finder

### Rediscover your school and college memories.

A modern student information form designed to help users look for photos
from their school or college life.

**Built with HTML · CSS · JavaScript**
:::

------------------------------------------------------------------------

## ✨ About the Project

**Student Photo Finder** is a web-page interface where students can
enter details about their school or college background. It is designed
to make it easier to search for old student-life photos when those
photos are available in a school's or college's database.

The form adapts to the information the user selects, keeping the
experience straightforward for both school and college students.

> **Note:** A photo can only be displayed if a matching photo is
> available in the connected database. The HTML page provides the
> interface; the actual search and database behaviour depends on the
> JavaScript and backend/database implementation.

## 🌟 Features

-   **School and college selection** --- choose your student category.
-   **Location details** --- select a State/Union Territory and enter
    your district.
-   **Institution details** --- enter your school or college name.
-   **Current study status** --- choose whether you are currently
    studying.
-   **Academic fields** --- semester, branch, class, stream, or
    passed-out year, depending on the selections.
-   **Search feedback popups** --- introductory information, a searching
    state, and a photo-result interface.
-   **Simple form experience** --- clearly labelled inputs and selection
    fields.

## 🧰 Tech Stack

  Technology   Purpose
  ------------ ----------------------------------------------
  HTML5        Page structure and form elements
  CSS3         Layout, styling, and responsive presentation
  JavaScript   Form interactions and dynamic behaviour

## 📁 Project Structure

``` text
student-photo-finder/
├── index.html
├── css/
│   └── style.css
└── js/
    └── script.js
```

The HTML file loads the stylesheet from `css/style.css` and the
JavaScript file from `js/script.js`. Keep these paths unchanged unless
you also update the references in `index.html`.

## 🚀 Run Locally

1.  Clone this repository:

    ``` bash
    git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
    ```

2.  Open the project folder.

3.  Make sure `css/style.css` and `js/script.js` are in the folders
    shown above.

4.  Open `index.html` in your browser.

For a smoother development workflow, open the folder in Visual Studio
Code and use the **Live Server** extension.

## 📝 Information Collected by the Form

Depending on the selections made, the form can ask for:

-   Student type: School or College
-   State / Union Territory and district
-   School or college name
-   Current studying status
-   College semester and branch
-   School class and stream
-   Passed-out year
-   Full name
-   Register number

Only collect and process personal information with the user's knowledge
and appropriate privacy safeguards.

## 🔧 Future Improvements

Possible next steps include:

-   Connect the form to a secure backend and photo database.
-   Implement reliable matching using submitted student details.
-   Add clear handling for no-match and search-error results.
-   Improve input validation and accessible form feedback.
-   Publish a privacy policy explaining how submitted information and
    photos are handled.

## 🔒 Privacy

This project includes personal and educational fields. Before deploying
it publicly, explain what information is collected, why it is needed,
where it is stored, who can access it, and how users can request its
deletion. Do not connect real student records or photos without the
necessary permissions and security measures.

## 🤝 Contributing

Suggestions and improvements are welcome!

1.  Fork the repository.
2.  Create a branch for your change.
3.  Commit your changes.
4.  Open a pull request describing the improvement.

## 📄 License

No license has been specified yet. Add a `LICENSE` file before allowing
others to reuse, modify, or distribute this project.

------------------------------------------------------------------------

::: {align="center"}
**Made with ❤️ for bringing back school and college memories.**
:::
