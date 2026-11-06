# Intelligent Document Processing vs Traditional Optical Character Recognition

*updated October, 2026*

# Executive Summary

Optical Character Recognition (OCR) is the traditional technology used to
retrieve machine-readable information from forms. Intelligent Document
Processing (IDP) builds on OCR’s pixel to raw-text conversion capability by
replacing manual form classification rules and manually-defined field
coordinates with AI models trained on sample forms.

# Background

Digitizing information on a typed or handwritten form is traditionallyhandled
with Optical Character Recognition (OCR), which converts the information on
documents into machine-readable text. That raw text is then matched to
specific form types and fields using a set of “rules” primarily based on the
forms’ physical layout.

IDP replaces the rigid, manually-created  “rules” with machine learning and
generative AI models that can classify forms and extract their data by
"learning" these patterns themselves. This approach to digitizing forms is
commonly called Intelligent Document Processing (IDP).

The IDP landscape is rapidly evolving and contains a confusing array of
vendors and terminology. This document considers the use case of extracting
machine-readable field names and values (*key-value pairs*) from documents
submitted online, providing an overview of IDP approaches and tradeoffs.

# IDP and AI: flexibility, accuracy, and other tradeoffs

Intelligent document processing is supported by models that are trained to:

1. convert images to text
2. classify documents (*e.g.*, answer the question "what kind of form is this?")
3. extract information from documents as key-value pairs

The last two items are what IDP offers over traditional OCR. Rather than
having a person set up rules to identify form types and create templates
based on the x/y coordinates of form fields, trained models can "learn"
this information.

At a high level, there are two types of AI models used by IDP products:

1. Traditional machine-learning (ML) models that are trained on specific forms.
2. Large Language Models (LLMs) that extract form data "on the fly," 
   without specific training.

The first approach requires more up-front setup, and the models must be
retrained when a form changes. The second approach is more flexible but less
accurate Below are a few use cases suited to each.

| Tool | Text Extraction Use Cases | Cost and Compute |
|---|---|---|
| ML-Based IDP | • Forms with a layout that changes infrequently and on a known timeline (for example, an IRS 1040)<br>• Forms with a complex layouts (for example, "crowded" forms with multiple fields and data types on the same line)<br>• Forms with consistent content, even if there are multiple variations of the physical layout (for example, W2s from multiple payroll providers)<br>• When consistent results are critical<br>• When usage of LLM-based tools is curtailed by organizational policy | • Compute costs are front-loaded during setup and model training<br>• Form data extraction requires less compute than an LLM-based approach<br>• Pricing model is often a flat, per-page rate |
| LLM-based IDP | • Forms with a frequently changing layout<br>• Mixed document types<br>• Low-volume forms (not enough examples to justify model training)<br>• Frequently changing field extraction requirements<br>• Scenarios that require interpretation of form text (for example, summarizing a narrative section) | • No up-front investment is required for setup and model training<br>• Per-form data extraction requires more compute resources than the ML-based approach<br>• Pricing is less predictable and is often charged per-token |

# Comparing IDP services

The IDP vendor space is crowded and isn't something we track closely.
However, because many vendor offerings are built on top of services hosted by
popular cloud providers, it's worth understanding the capabilities of those
services.

[This page](comparing-foundational-idp-services) contains an informal
comparison of IDP-related services provided
by Amazon AWS and Microsoft Azure.
