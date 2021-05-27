The "main event" of this template is automatic citations.
It makes citing and maintaining large lists of publications easy.

## Basic Use

The template comes with a basic setup for automatic citations that should meet the needs of most people.
If you just want to get started as quickly as possible, follow these instructions.

Input the sources you want to cite in [`/_data/sources.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/sources.yaml), [push the new file to GitHub](Get-Started#edit-your-site), and citations will be automatically generated and saved to [`/_data/citations.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/citations.yaml).
The citations can then be displayed in a [[variety of ways | Components]] anywhere on your site.

In `sources.yaml`, just provide an id for the paper (and some additional metadata if you want), and the template will fill in the authors, publisher, date, etc. using [Manubot](https://manubot.org/).

_Example:_

```yaml
# a source
- id: doi:10.12345
  image: https://image-database.com/some-image
  tags:
    - biology
    - big data
    - medicine
  repo: your-lab/some-repo
  extra-links:
    - type: source
      link: https://github.com/your-lab/some-repo
    - type: website
      text: My Personal Website
      link: http://some-website.com/

# another source
...
```

**`id`**

Identifier that [Manubot](https://manubot.org/) can understand and cite:

An identifier type (like `doi`, `url`, `isbn`,  `pmc`, `pmcid`, `pubmed`, `arxiv`, etc.), then a `:`, then the id of the paper.

[See here](https://github.com/manubot/manubot/blob/main/manubot/cite/handlers.py) for a full list of identifier types that Manubot supports.

**`image`**

Url to a striking image for the source.

**`tags`**

List of tags for the source.

See the [[tags component | Components#tags]].

**`repo`**

GitHub repo for the source to automatically fetch additional tags (aka "topics") from.

**`extra-links`**

List of supplementary links for the source, aside from the one Manubot generates for the citation.

See the [[link component | Components#link]].

**`date` / `authors` / `publisher` / other**

In rare cases, you may want to override information that Manubot generates for the citation.
Any field you manually put in the input will be passed through untouched to the output.
Dates should be `YYYY-MM-DD`.

## Advanced Use

To make things easier to explain, here are some definitions:

- **source** - a book, article, web page, film, or any other published item you want to cite
- **metasource** - a single item that lists multiple sources, like how an author's [ORCID number](https://orcid.org/) can be used to get a list of their published works
- **citation** - a reference to a source, usually containing detailed information about it, like author(s), publisher, publish date, url, issue number, journal, etc.

The diagram below explains how automatic citations work in the template.
It may seem a bit complicated, but the most important thing to know is that you provide the input (on the left), the template automatically processes the input (in the middle), and outputs complete citations (on the right).

![](https://user-images.githubusercontent.com/8326331/119867215-a765f100-beeb-11eb-8698-2ad4fa337f91.png)

The automatic citations are constructed with plugins such that they can be extended to include other types of metasources.
In the future, we plan to add other metasources besides ORCID, like NCBI and Google Scholar.
If you know a bit about programming in Python, you can write your own plugin, say to get Professors' publications automatically from a University database.

#### Cache

If you have [hundreds of sources](https://greenelab.com/research/), generating the citations for all of them can take a while.
To save time, when going through the list of source, the template skips ones that are already in [`/_data/citations.yaml`](https://github.com/greenelab/lab-website-template/blob/main/_data/citations.yaml) (that have the same `id` field).
To clear this "cache", simply delete the output file.
Or if you want to re-generate the citation for a particular source, find its entry in `citations.yaml` and delete it.

**Note:** Even if a source is skipped, any field you manually put in the input will still be copied over.
