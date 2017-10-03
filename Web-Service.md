# Overview
The web service for this project will have a number of responsibilities. This investigation will try to determine which technologies would be the most suitable for the given tasks.

## Responsibilities
The following list outlines the list of responsibilities for this web service.
1. Must provide a REST API for the mobile application.
2. Must be capable of interacting with a database for storing user data.
3. Must be deployable to Azure.
4. Must be able to extract text from an image.

## Technologies
Based on the responsibilities listed above, Python 3 seems to be a suitable language for the following reasons.
1. Flask  
The [Flask](http://flask.pocoo.org/) micro-framework is a lightweight framework that can be used to provide a REST API.
2. MongoDB  
[MongoDB](https://www.mongodb.com/), a NoSQL, document database seems suitable for this project as each receipt could be treated as a new document. There are drivers available for Python 3 to interact with MongoDB.
3. Azure  
Azure offers both Windows and Linux based operating systems. However, this is not an issue as Python can be compiled for any operating system with a Python compiler installed.
4. Test extraction  
This is possibly the most important reason for choosing Python. It offers binding to OCR (Optical Character Recognition) libraries such as [pytesseract](https://pypi.python.org/pypi/pytesseract) for the [tesseract](https://github.com/tesseract-ocr/tesseract) library. However, Python, unlike C++ which the tesseract library is written in, allows for quick prototyping.
