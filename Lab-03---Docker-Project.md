# Project Overview 
* Using Docker to host an apache web server with a mysql database. 
* Here is step by step how I did this 
1. First Had to create a new directory where I would store my docker configuration files 
2. Create a dockerfile for the apache web server, in the directory just created and write the following code 
* FROM httpd:2.4

COPY ./public-html/ /usr/local/apache2/htdocs/
This Dockerfile uses the official Apache Docker image from Docker Hub and copes the contents of the 'public-html' directory yto the Apache document roott. 