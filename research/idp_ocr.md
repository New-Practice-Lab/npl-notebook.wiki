# \[draft\] Intelligent Document Processing vs Traditional Optical Character Recognition

*updated October, 2026*

# Executive Summary

Optical Character Recognition (OCR) is the traditional technology used to retrieve machine-readable information from forms. Intelligent Document Processing (IDP) builds on OCR’s pixel to raw-text conversion capability by replacing manual form classification rules and manually-defined field coordinates with AI models trained on sample forms.

# Background

Digitizing information on a typed or handwritten form is traditionally handled with Optical Character Recognition (OCR), which converts the information on documents into machine-readable text. That raw text is then matched to specific form types and fields using a set of  “rules” primarily based on the forms’ physical layout.

IDP replaces the rigid, manually-created  “rules” with machine learning and generative AI models that can classify forms and extract their data by “learning” these patterns themselves. This approach to digitizing forms is commonly called Intelligent Document Processing (IDP).

The IDP landscape is rapidly evolving and contains a confusing array of vendors and terminology. This document considers the use case of extracting machine-readable field names and values (*key-value pairs*) from documents submitted online, providing an overview of IDP approaches and tradeoffs.


# IDP and AI: flexibility versus accuracy

Intelligent document processing is supported by models that are trained to:

1. convert images to text  
2. classify documents (*e.g.*, answer the question “what kind of form is this?”)  
3. extract information from documents as key-value pairs

The last two items are what IDP offers over traditional OCR. Rather than having a person set up rules to identify form types and create templates based on the x/y coordinates of form fields, trained models can “learn” this information.

At a high level, there are two types of models used by IDP products:

1. Traditional machine-learning models that are trained on specific forms.  
2. Large Language Models (LLMs) that extract form data without additional training.

The first approach requires more up-front setup, and the models must be retrained when a form changes. The second approach is more flexible but less accurate. Below are a few questions to consider when navigating this tradeoff:

* Will your IDP service need to determine what type of form is being submitted?  
* Will users be submitting multiple forms at one time?  
* How often will your forms be updated?  
* How complex is the form?  
* Do your forms have multiple layouts? For example, a W2 always contains the same information, but its layout varies depending on the payroll provider.  
* Will people submitting documents review the results of the data extracted by IDP?  
* How many forms do you expect to process in a minute? An hour? A day?  
* Will any of the above answers change if multiple agencies/programs share an IDP service?  
* How will the form data be used?

# Comparing IDP services

The IDP vendor space is crowded and isn't something we track closely.
However, because many vendor offerings are built on top of services hosted by
popular cloud providers, it's worth understanding the capabilities of those
services.

[This page](comparing-foundational-IDP-services.md) contains an informal
comparison of IDP-related services provided
by Amazon AWS and Microsoft Azure.
