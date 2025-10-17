# Captcha Solver Application

This is a single-file, responsive HTML application designed to act as a basic Captcha solver interface. It allows users to view a captcha image and submit their interpretation.

## Features

-   **Dynamic Image Loading**: Loads captcha images from a URL specified in the query parameter `?url=https://.../image.png`.
-   **Default Captcha**: If no URL is provided, it defaults to displaying `sample.png`.
-   **Client-side Validation (for default)**: For the `sample.png` image, the application includes a hardcoded solution for demonstration purposes.
-   **Responsive Design**: Built with Tailwind CSS to ensure a good user experience across various device sizes.

## How to Use

1.  **Open `index.html`**: Simply open the `index.html` file in your web browser.
2.  **Default Mode**: By default, the `sample.png` captcha will be displayed. Type "ADCUR3" (case-insensitive) into the input field and click "Submit" to see the success message.
3.  **Custom Captcha**: To load a custom captcha image, append `?url=YOUR_IMAGE_URL` to the `index.html` path in your browser. For example: `file:///path/to/index.html?url=https://example.com/some-captcha.png`. For custom URLs, the application will simply display the image and allow you to submit text, but no automated validation will occur.

## Project Structure

-   `index.html`: The main single-file HTML application.
-   `README.md`: This README file.
-   `LICENSE`: The MIT License for this project.
-   `sample.png`: The default captcha image used when no URL is provided.

## Technologies Used

-   HTML5
-   Tailwind CSS (via CDN)
-   Vanilla JavaScript