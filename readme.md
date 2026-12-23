# Blog 1.0.2

Blog for your website. Extension for Yellow. Developed by Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to install an extension

[Download ZIP file](https://github.com/annaesvensson/yellow-blog/archive/refs/heads/main.zip) and copy it into your `system/extensions` folder. [Learn more about extensions](https://github.com/annaesvensson/yellow-update).

## How to use a blog

The blog is available on your website as `http://website/blog/`. To create a new blog page, add a new file to the blog folder. Set `Published` and other [page settings](https://github.com/annaesvensson/yellow-core#settings-page) at the top of a page. Dates should be written in the format YYYY-MM-DD. The publishing date will be used to sort blog pages. Use `Tag` to group similar pages together. You can use `[--more--]` to add a page break at the desired spot.

If you want to edit blog pages in a [web browser](https://github.com/annaesvensson/yellow-edit), you can do this on your website at `http://website/edit/blog/`. If you want to edit blog pages in a [text editor](https://github.com/annaesvensson/yellow-core), take a look inside your `content/3-blog` folder. Here are some tips. At the top of a page you can change `Title` and other [page settings](https://github.com/annaesvensson/yellow-core#settings-page). Below you can change text and images. [Learn more about text formatting](https://github.com/annaesvensson/yellow-markdown).

## How to customise a blog

You can customise the appearance of your website with HTML and CSS. The HTML for the blog start page can be customised in file `system/layouts/blog-start.html`, the CSS can be customised in the current theme. [Learn more about HTML and CSS](https://github.com/annaesvensson/yellow-core#how-to-customise-html-and-css).

## How to show blog information

You can use shortcuts to show information about the blog:

`[blogauthors]` for a list of authors  
`[blogtags]` for a list of tags  
`[blogyears]` for a list of years  
`[blogmonths]` for a list of months  
`[blogpages]` for a list of pages, published order  

The following arguments are available:

`StartLocation` = location of blog start page, `auto` for automatic detection  
`ShortcutEntries` = number of entries to show per shortcut, 0 for unlimited  
`FilterTag` = show pages with a specific tag, `[blogpages]` only  

## Examples

Content file for blog:

    ---
    Title: Blog example page
    Published: 2020-04-07
    Author: Anna Svensson
    Layout: blog
    Tag: Example
    ---
    This is an example page.

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut 
    labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris 
    nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit 
    esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt 
    in culpa qui officia deserunt mollit anim id est laborum.

Content file for blog, with page break:

    ---
    Title: Fika is good for you
    Published: 2020-06-01
    Author: Anna Svensson
    Layout: blog
    Tag: Example, Coffee
    ---
    Fika is a Swedish custom. It's a social coffee break where people 
    gather to have a cup of coffee or tea together. You can have fika with 
    colleagues at work. You can invite your friends to fika. Fika is such 
    an important part of life in Sweden that it is both a verb and a noun. 
    How often do you fika? [--more--]

    [image photo.jpg "This is an example image"]

Content file with blog information:

    ---
    Title: Overview
    ---
    ## Pages

    [blogpages]

    ## Tags

    [blogtags]

Showing list of pages, different number of entries:

    [blogpages /blog/ 0]
    [blogpages /blog/ 3]
    [blogpages /blog/ 10]

Showing list of pages, with a specific tag:

    [blogpages /blog/ 0 coffee]
    [blogpages /blog/ 0 milk]
    [blogpages /blog/ 0 example]

Making links to blog:

    [See all pages](/blog/)
    [See pages of 2020](/blog/published:2020/)
    [See pages by Anna Svensson](/blog/author:anna-svensson/)
    [See pages about coffee](/blog/tag:coffee/)
    [See blog example page](/blog/blog-example-page)

Configuring blog address in the system settings, URL is automatically detected:

    BlogStartLocation: auto
    BlogNewLocation: @title

Configuring blog address in the system settings, URL with publishing date:

    BlogStartLocation: /blog/
    BlogNewLocation: /blog/@date/@title

Configuring blog address in the system settings, URL with subfolder for each year:

    BlogStartLocation: /blog/
    BlogNewLocation: /blog/@year/@title

## Settings

The following settings can be configured in file `system/extensions/yellow-system.ini`:

`BlogStartLocation` = location of blog start page, `auto` for automatic detection  
`BlogNewLocation` = location for new blog pages, [supported placeholders](#settings-placeholders)  
`BlogFilePrefix` = use publication date as numerical prefix, 1 or 0  
`BlogShortcutEntries` = number of entries to show per shortcut, 0 for unlimited  
`BlogPaginationLimit` = number of entries to show per page, 0 for unlimited  

<a id="settings-placeholders"></a>The following placeholders for new blog pages are supported:

`@title` = page title  
`@author` = page author  
`@tag` = page tag for categorisation  
`@timestamp` = page publication date as timestamp  
`@datetime` = page publication date, YYYY-MM-DD HH:MM:SS format  
`@date` = page publication date, YYYY-MM-DD format  
`@year` = page publication year  
`@month` = page publication month  
`@day` = page publication day  

<a id="settings-files"></a>The following files can be customised:

`content/shared/page-new-blog.md` = content file for new blog page in a [web browser](https://github.com/annaesvensson/yellow-edit)  
`system/layouts/blog-start.html` = layout file for blog start page  
`system/layouts/blog.html` = layout file for individual blog page  
