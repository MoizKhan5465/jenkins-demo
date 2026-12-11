# Simple Calculator

A browser-based calculator for addition, subtraction, multiplication, and division.

## Run

Open `index.html` in a browser, or serve the project locally with:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Run with Docker

Build the image and start the calculator:

```sh
docker build -t simple-calculator .
docker run --rm -p 8080:80 simple-calculator
```

Then visit <http://localhost:8080>.

## Test

```sh
python3 -m unittest -v
```
