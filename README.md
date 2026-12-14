Template (AZTI presentations)
============================

This is a template for presentations inspired (but not identical) by the format in PPTX in AZTI. 

Below, I provide some instructions on how to use this template and how to adapt it to your own presentation. 
I assume that the user has already some experience making presentations using [Quarto](https://quarto.org/).

> **Important**
> The default output format of this template is [Revealjs](https://quarto.org/docs/presentations/revealjs/). 
> There are some another [output formats](https://quarto.org/docs/presentations/) available,
> but the design of this template may change. I suggest you use PowerPoint if you want to use
> PPTX as your main format. 

## First step: Get the Quarto code

This is the [minimalista repository](https://github.com/GiancarloMCorrea/AZTI-revealjs-template/tree/minimalista). 
You can clone it to have it on your computer.

## Second step: Adapt it to your own case

Once you have the code on your computer, you may want to use it to make your own presentation. There are two ways to do this:

1. Copy the entire folder (*AZTI-revealjs-template*) to a desired location on your computer and rename it (e.g., *MyFirstPresentation*).
Start modifying the **AZTI-template.qmd** file to make your own presentation. You can change the file name if you want.

## Instructions

### Images

**All** your images should be located in the *images* folder. 

### Title slide

The background color is black and font color is white. Include title, authors, and affiliations.

### Last slide

There is no format for this slide. You can make your own design here using your Quarto skills. I personally like the black background and the white AZTI logo.

### References

Include references in a Bibtex file (e.g., `references.bib`). See [this tutorial](https://bibtex.eu/quarto/).

## Add a laser pointer

A blue pointer is included. Use it by pressing `q` on your keyboard.

## Share your presentation

There are several ways to do it, I like to do it by uploading the HTML to my website and then sharing the URL. 
But if you do not have a website, the most simple way is creating a PDF from the HTML file. Follow [these steps](https://quarto.org/docs/presentations/revealjs/presenting.html#print-to-pdf) to do so.

When generating a PDF, its size might be too large. You can use [this tool](https://www.adobe.com/acrobat/online/compress-pdf.html) by Adobe to compress your PDF.

## Suggestions

Please, [contact me](mailto:gmoron@azti.es) if you have any suggestions or questions. My experience using Quarto and HTML is limited, but I will do my best to incorporate your comments. 