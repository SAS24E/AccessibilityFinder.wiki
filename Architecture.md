# Architecture

The project follows an MVC-style structure to organize code and maintain scalability.

## Frontend
- HTML, CSS, JavaScript
- Bootstrap 5 for responsive UI
- MapLibre GL JS for rendering interactive maps

## Backend
- PHP 8
- MySQL database with PDO for secure queries
- Session-based authentication
- Server-side validation on all forms

## Project Structure
/application  
 ├── controllers  
 ├── models  
 └── views  

/public  
 ├── css  
 ├── js  
 ├── images  
 └── index.php

## Hosting
The project is deployed using InfinityFree.  
All public files reside in `/htdocs`, and routing is configured through `public/index.php`.
