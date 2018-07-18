Welcome to the trackDb wiki!

In this wiki you'll find information on

- how to set up your work environment
- how to see what would your changes look like
- how to send a so called "Pull Request" with your changes
- how to get your changes reflected in the main instance of the Genome browser

### Warning

The [UCSC Genome Browser](https://en.wikipedia.org/wiki/UCSC_Genome_Browser) is one heck of a beast. A gigantic web application, whose development started when generating HTML as an output of an executable seemed like a good idea, we can only hypothesize that not a lot of thought has been given to the overall architecture of the whole system, let alone its extensibility.

In the context of this document, let the previous paragraph warn you that what we describe here can be summarized as a "pile of hacks". In many ways, the proposed solutions are mostly workarounds, which can be under no circumstances considered to be of "production quality".

Proceed and be **bold**.

### Introduction

Although the UCSC Genome Browser hosts the data it shows in a DB, the description of this data (and the way it is presented) can be found in a so called `trackDb` -- a folder full of text files that  

### Setting up your work environment

### Testing your changes semi-locally

### Sending a "Pull Request"

### Getting your changes into the main Genome browser

### Technical details

- Install `libjson-pp-perl` on Debian-based unix boxes