# go-goquery-scraper

# Go Web Scraper with goquery

A simple Go application that demonstrates web scraping using the goquery library to extract blog post titles from a website.

## Overview

This project scrapes blog post titles from golangcode.com using Go's standard HTTP library and the goquery package for HTML parsing and DOM manipulation.

## Prerequisites

- Go 1.16 or higher installed on your system
- Internet connection to fetch web pages

## Installation

1. Clone or download this repository

2. Install the required goquery dependency:
```bash
go get github.com/PuerkitoBio/goquery
```

3. Initialize the Go module (if not already done):
```bash
go mod init go-goquery-scraper
go mod tidy
```

## Usage

Run the application:
```bash
go run main.go
```

The program will fetch the latest blog titles from golangcode.com and display them in the console with a dash prefix.

## Code Structure

### Main Function
- Prints the program name
- Calls `GetLatestBlogTitles()` with the target URL
- Handles errors and displays the scraped titles

### GetLatestBlogTitles Function
Takes a URL string as input and returns the scraped blog titles along with any errors encountered.

**Steps:**
1. Makes an HTTP GET request to the specified URL
2. Creates a goquery document from the response body
3. Finds all elements with the class `.post-title`
4. Extracts and concatenates the text content with dash prefixes
5. Returns the formatted string of titles

## Dependencies

- `net/http` - Standard library for HTTP requests
- `github.com/PuerkitoBio/goquery` - jQuery-like HTML parsing library for Go

## Error Handling

The application handles two main error scenarios:
- HTTP request failures (network issues, invalid URLs)
- HTML parsing failures (invalid response format)

## Example Output

```
Go-query
Blog title:
- How to Parse JSON in Go
- Working with Files in Go
- Understanding Go Interfaces
```

## Customization

To scrape a different website:
1. Change the URL in the `main()` function
2. Update the CSS selector in `doc.Find()` to match the target website's HTML structure

Example:
```go
doc.Find(".your-custom-selector").Each(func(i int, s *goquery.Selection) {
    // Your custom extraction logic
})
```

## Notes

- Always respect website terms of service and robots.txt when scraping
- Add rate limiting for production use to avoid overwhelming servers
- The `defer resp.Body.Close()` statement ensures proper resource cleanup

## License

This project is provided as-is for educational purposes.