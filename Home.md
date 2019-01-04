Welcome to the cfgmgmtcamp.eu wiki!

This is a wiki on how we create our website using Hugo CMS.  
The wiki explains how you can create content, it does not go into details on how the content is created.  

Some basics on Hugo CMS.  

## Building ##

We use the Makefile to build our site, and recommend you do the same.  
You need to have HugoCMS, use ```go get github.com/gohugoio/hugo``` to install HugoCMS
If this doesn't work, please refer to the Hugo CMS documentation on [https://github.com/gohugoio/hugo](https://github.com/gohugoio/hugo)

The Makefile build and serves the website.

- ```make``` : builds the website using Hugo
- ```make serve``` : builds the website and serves it locally usally on port 1313
- ```make draft``` : builds the website including any draft, archived or future posts


### Structure ###

```bash
├── assets
│   └── images
│       └── sponsors
├── config.toml
├── content
│   ├── fringes
│   ├── posts
│   ├── room
│   ├── schedule
│   │   ├── monday
│   │   ├── tuesday
│   │   └── wednesday
│   ├── speaker
│   └── sponsors
├── data
│   ├── days.yaml
│   ├── sponsorlevels.yaml
│   └── timeslots.yaml
├── Makefile
├── public
├── README.md
├── resources
├── static
│   ├── files
│   │   └── sponsordoc.pdf
│   ├── images
│   │   ├── campus.png
│   │   ├── logo.png
│   │   ├── logo_top.png
│   │   └── socialeventmap.png
│   └── speakers
└── themes
    └── cfgmgmtcamp
```
For the purpose of creating content the ```content/``` folder is the most important.  

The structure shows the following different content types:

- fringes : this contains the fringe event pages
- posts : this contains the blog posts of the website
- room : this refers to the rooms at the venue
- schedule : this is the talk schedule folder and contains the sub folders per day for creating a grid overview of the talks
- speaker : this contains the speaker pages
- sponsors : this contains the sponsor data

The ```public/``` and the ```resource/``` folders is where HugoCMS outputs the website pages.  

- The ```public/``` folder contain html, image and other output data, if you use the Makefile, it will compress all pages using gzip.
- The ```resources/``` folder contains the data HugoCMS uses as resources to generate output from.

