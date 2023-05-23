# Welcome to the Blog wiki!  
## How to build a blog using hugo
```bash
hugo new site Blog -f yml
cd Blog
git clone https://github.com/adityatelange/hugo-PaperMod themes/PaperMod --depth=1 --branch v6.0
```
### Edit content/archives.md
```markdown
---
title: "Archive"
layout: "archives"
url: "/archives/"
summary: archives
---
```
### Edit content/search.md  
```markdown
---
title: "Search"
layout: "search"
summary: "search"
placeholder: "type keyword here"
---
```
### Edit config.yml
You can change my configuration according to your personal preferences.
```yml
baseURL: "https://mgmcn-blog.netlify.app/"
title: MGMCN's blog
paginate: 5
theme: PaperMod

enableRobotsTXT: true
buildDrafts: false
buildFuture: false
buildExpired: false

minify:
  disableXML: true

menu:
    main:
        - identifier: search
          name: Search
          url: /search/
          weight: 5
        - identifier: archive
          name: Archive
          url: /archives/
          weight: 6
        - identifier: categories
          name: Categories
          url: /categories/
          weight: 10
        - identifier: tags
          name: Tags
          url: /tags/
          weight: 20
        - identifier: wiki
          name: Wiki
          url: https://github.com/MGMCN/Blog/wiki
          weight: 30

outputs:
    home:
        - HTML
        - RSS
        - JSON

params:
  env: production
  description: "MGMCN's blog"
  keywords: [MGMCN, Blog]
  author: Me
  DateFormat: "January 2, 2006"
  defaultTheme: auto
  disableThemeToggle: false
  ShowReadingTime: true
  ShowShareButtons: true
  ShowPostNavLinks: true
  ShowBreadCrumbs: true
  ShowCodeCopyButtons: true
  ShowWordCount: true
  ShowRssButtonInSectionTermList: true
  UseHugoToc: true
  disableSpecial1stPost: false
  disableScrollToTop: false
  comments: false
  hidemeta: false
  hideSummary: false
  showtoc: false
  tocopen: false

  assets:
    disableHLJS: false

  label:
    text: "Home"

  homeInfoParams:
    Title: "Hi peeper 🤪"
    Content: > 
        Welcome to MGMCN's blog
        
        - 本来是不想搭建博客的...因为觉得麻烦...同时我本人也不太喜欢写文章分享

        - 但最终还是决定搭建一个...看了看花哨的主题...最终选了个简约主题

        - 我会在本博客上不定期记录下自己学习的新技术

        - 主要会分享一些在日🇯🇵IT的实习经历

        - 本博客不提供互动

        - 联系请邮我

  socialIcons:
    - name: github
      url: "https://github.com/MGMCN"
    - name: email
      url: "mailto:takayamachina[at]gmail.com"

  editPost:
    URL: "https://github.com/MGMCN/Blog/content"
    Text: "Edit"
    appendFilePath: true

  fuseOpts:
    isCaseSensitive: false
    shouldSort: true
    location: 0
    distance: 1000
    threshold: 0.4
    minMatchCharLength: 0
    keys: ["title", "permalink", "summary", "content"]

pygmentsUseClasses: true
markup:
  highlight:
    noClasses: false
```
### Create archetypes/default.md
```markdown
---
title: "{{ replace .Name "-" " " | title }}"
date: {{ .Date }}
draft: true
categories: []
tags: []
summary: summary
author: "Me"
showToc: false
TocOpen: false
hidemeta: false
comments: false
disableShare: false
disableHLJS: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
UseHugoToc: true
---
```
### Run
The structure of your Blog directory should now be 👇🏻
```bash
$ ls
.
├── archetypes
│   └── default.md
├── config.yml
├── content
│   ├── archives.md
│   └── search.md
├── data
├── layouts
├── resources
├── static
└── themes
    └── PaperMod
$ hugo server
```
### New a post
```bash
$ hugo new --kind post posts/post_name
```
When you finish editing the post, don't forget to set draft to false.
# Done