# CAPTCHA Challenge Solver

This is a simple, single-file responsive web application designed to present a CAPTCHA challenge and allow users to enter their solution. It utilizes Tailwind CSS for a modern and clean user interface.

## Features

-   **Responsive Design**: Adapts to various screen sizes using Tailwind CSS.
-   **Dynamic Image Loading**: Loads CAPTCHA images either from a default local file (`sample.png`) or from a URL specified in the query string.
-   **User Input and Submission**: Provides an input field for the user to type the CAPTCHA text and a button to submit their attempt.
-   **Basic Verification**: For the default `sample.png` image (which displays "ADCR3"), the application provides immediate feedback on whether the user's input is correct.
-   **Dynamic CAPTCHA Handling**: When a CAPTCHA image is loaded from an external URL, the application displays the image and allows submission, but notes that programmatic verification is not possible without an OCR (Optical Character Recognition) engine.

## Usage

To run this application, simply open the `index.html` file in your web browser. Ensure that `sample.png` is located in the same directory as `index.html`.

### Loading Custom CAPTCHA Images

You can specify an external image URL using the `url` query parameter. For example:

```
index.html?url=https://example.com/some-captcha-image.png
```

When a custom URL is provided, the application will display that image. However, it will not be able to verify the text programmatically, as it does not include an OCR engine.

### Example (with default `sample.png`)

1.  Open `index.html`.
2.  You will see the `sample.png` image with the text "ADCR3".
3.  Enter "ADCR3" (case-insensitive) into the input field and click "Submit CAPTCHA".
4.  A "Correct!" message will be displayed.
5.  If you enter incorrect text, an "Incorrect." message will be shown.

## Technologies Used

-   **HTML5**: Structure of the web page.
-   **Tailwind CSS**: For styling and responsive design.
-   **JavaScript**: For dynamic content loading, URL parameter handling, and user interaction.

## Local Development

No build steps are required. Just open `index.html` in your browser.
