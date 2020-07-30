
# THE DATASET SITE GENERATOR IS NOW DEPRECATED

Please upgrade your dataset site to use the [`dataset-site-template`](https://github.com/openactive/dataset-site-template) instead, either directly or via one of the [many libraries available](https://developer.openactive.io/publishing-data/dataset-sites#net-php-and-ruby-libraries).

Full instructions are available at https://developer.openactive.io/publishing-data/dataset-sites. Once you have followed these instructions **remove your old GitHub repository that was previously forked from this repository**.

# Original documentation

This page provides an overview of the purpose and use of a Dataset Site. Its aim is to help anyone in an organisation create a Dataset Site for their data (not just the developers).

> As with all of Openactive, your feedback would be hugely appreciated. Please create an issue on the [issue tracker](https://github.com/openactive/dataset-site-generator/issues) with any feedback or if anything is unclear, or comment on the guides directly.

## What is the Dataset Site Generator?

The Dataset Site Generator allows providers to create a subsite that contains license info and other metadata. A dataset homepage and documentation are required for providers opening their data, and the generator provides this and more. The Dataset Site Generator includes a template Dataset Site, and complete step-by-step guides designed for non-technical users.

## What does a Dataset Site look like?

Take a look at examples from [British Cycling](https://britishcycling-oa.github.io/) and [GoodGym](https://goodgym-oa.github.io/).

## What does a Dataset Site do?

The purpose of a Dataset Site is to provide:

- A web page that can be referenced when discussing the dataset.
- A human and machine readable licence associated with the data (the Dataset Page contains invisible metadata which allows its details to be read automatically).
- A human and machine readable rights statement to specify how dataset users (innovators who want to build on top of/use your data) should attribute your data.
- An accessible "single point of truth" that explains where the data can be found.
- Details ("documentation") and historical record ("changelog") relating to the format of the data, including the specifications it follows, and the data fields it contains.
- A place where the community can contribute with comments, and raise issues.
- A mailing list to which the data users can subscribe to, to get updates about changes to the data format, specifications and fields.

## What does the Dataset Site Generator create?

The Dataset Site Generator and associated guides very quickly create a minimal Dataset Site covering all of the criteria above, using freely available, open source tools. A generated site contains features sufficient for publishing a single dataset, which in most cases is enough for initial publishing of data relating to Openactive.

Additional datasets can be easily added later, please raise an issue on this repository to request a guide for this.

## Do I need to be really techy to do this?

Not at all. There are no risks associated with just having a go at using the guides in the next section. If it all goes wrong, you can just delete the repositories (defined in the next section) you've created and start again.

## I am non-techy. What is GitHub?

GitHub is a place where the open source community can collaborate.

A further explanation of GitHub terms to make this easier:
- *Repository*: A repository in GitHub is the name for a collection of Code, Issues, and a Wiki. The page you are looking at right now is inside a repository (this repository is called "dataset-site-generator". See the "openactive / dataset-site-generator" title at the top of the page).
- *Organisation*: This repository is called "dataset-site-generator", and it exists inside the organisation "openactive". See the "openactive / dataset-site-generator" title at the top of the page.
- *Wiki*: You are currently looking at the Wiki inside this repository (see the "Wiki" tab at the top of the page). A wiki is a collection of pages that can be easily edited. Some wikis are unrestricted (like this one), so they can be edited by anyone on GitHub (and all existing editors are notified of changes). Others are restricted to be editable only by GitHub users who have been granted access.
- *Code*: The code tab at the top of the page will show you the code in this repository, which can be edited.
- *Issues*: The issues tab at the top of the page is a place people can leave comments about the repository.
- *Fork*: Means to "copy", as in copy-and-paste a repository. A "fork" is a "copy" of a repository, and the forked repository always links back to the original. You can "fork" this repository to make your own Dataset Site by following one of the guides below.

## This all sounds great! How do I make a Dataset Site? What do I need to create?

Simply follow each of the steps below:

1. A GitHub account and GitHub organisation for you and your organisation, respectively.
  - If you don't already have these, follow the guide [in this document](https://docs.google.com/document/d/1pM8fse2x_grSulLPzQ2J5S_iTZH2LrnWcmEA0J0xTgI/edit). 

2. A repository, containing a Dataset Site, which can be "forked" (copied) from this repository.
  - Follow the guide [in this document](https://docs.google.com/a/imin.co/document/d/1L6_YIQfQJjlmS1uXDDWGRW-EkdcBZRnxpeXLMqfDxVc).

3. A Mailchimp mailing list
  - This allows dataset users (innovators who want to build on top of/use your data) to be kept up-to-date with changes to your data's format, spec and fields. Follow the guide [in this document](https://docs.google.com/document/d/1PTFULxYIUmiyZSnzaXcai2DbjIhHDFDU_WIjtTBCFkM/edit#heading=h.b2971ylun8i4) to create one of these.

4. A repository containing Documentation, which can be created new, following the examples of [others](https://github.com/britishcycling-oa/opendata).
  - This repository provides dataset users with documentation of data format, spec and fields, as well as allowing them to comment and raise issues. It also includes a historical record of changes to the data format, spec and fields (a "changelog"). Follow the guide [in this document](https://docs.google.com/document/d/1BPrxv1OAisFuTkschHDzvSPYWTZLMqTYjmcpcWZCVKE/edit#) to create one of these.

5. A Custom Domain for your Dataset Site
  - This officiates your dataset site, by linking it to your domain (e.g. [data.goskyride.com](http://data.goskyride.com), [data.pingengland.co.uk](http://data.pingengland.co.uk)). It's best to give your developers, or whoever has the password to your registrar (i.e. domain name), [this guide](https://docs.google.com/document/d/1BJ9VSsWgpbzKt6BQ8Jmol8r0aKwZ525erlT6Oh6g_wU/edit#).
  - For your Dataset Site, we recommend using a subdomain of the website where the data is available to users (e.g. [data.pingengland.co.uk](http://data.pingengland.co.uk) for data from www.pingengland.co.uk, instead of using [data.tabletennisengland.co.uk](http://data.tabletennisengland.co.uk)).

6. Links to your Dataset Site
  - To ensure your data is discoverable, we recommend linking to this Dataset Site from both:
     - The footer of your user-facing website (e.g. "The data on this site is available as [open data](http://www.pingengland.co.uk)" on pages in www.pingengland.co.uk).
     - An open data page or blog page on your main organisation website, if different from your user-facing website (e.g. a blog or page on www.tabletennisengland.co.uk).
     - Publicity through your networks and partners, in any newsletters, social media and as part of your existing engagement activity.