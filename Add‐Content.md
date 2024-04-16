How to add content to the website.


***

### add-page

steps for adding a page

{% assign accStep = 0 -%}
{{page.description}}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Discussion" -%} When adding a page to the site first consider where the page will be linked on the site. The *.md files for the pages on the website are all located in the _pages/ folder. The home page is the index.md at the top level of that folder. The [contacts](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/contacts) page linked in above the search box and in the branding footer is also there. The links in the topnav are subfolders of pages/ containing an index.md which is the main page of each of those. The same is true of the link in the footer but those are all grouped in _pages/bottom-links. For some of the _pages/ subfolders there are *.md files defining pages in addition to the index.md file, for others, any extra pages in that section are in subfolder along side of the index.md.

Note: all the content for the search page is located in the search/ folder and is discussed [elsewhere](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Notes/search-setup).

The easiest way to add a new page is to pick an existing page similar in design and located in a similar area on the site to the one you want to add and duplicate its folder. Delete any extra *.md files in that folder and then edit the index.md. You MUST alter the permalink to the relative url you want to use for the page first. If you don't then your new page and the one you copied will be fighting for that URL and each time you build the site, you will get one or the other of those two pages, but not both. You will need to edit the title and content but immediately change the permalink value and save the page to avoid confusion. {% include accordion/end-steps -%}

{% include docs/make-branch -%}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="make folder/index.md file for new page(s)" -%} Easiest way to add a new page is to copy an existing simular page already on the site. We have pages with file lists and ones that are just text.

A complex page like the [Careers](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.based%7D%7D/careers) page will require a developer to code the page. {% include accordion/end-steps -%}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Edit new page content" -%} Now that you have the new page(s) in place in the _pages/ folder edit each added page. You must change the permalink: value to a unique value or you will have two pages trying to be in the same place in your build and only one of them will work. The same is true for any redirect-from: values you have for the page.

You should edit the page title and its content for the needs of the TASK. {% include accordion/end-steps -%}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Add new page(s) to navigation.yml" -%} To add the page to the navigation one of that data blocks in _data/navigation.yml will need an edit. Which one depends on where you are adding the link.

See the discussion in the navigation.yml accordion on this [page](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Notes/YAML-files) for specifics about the organization on the navigation.yml file. {% include accordion/end-steps -%}

{% include docs/review-changes -%} {% include docs/run-one-pa11y -%} {% include docs/run-htmlproofer -%} {% include docs/run-pa11y -%} {% include docs/commit-changes -%} {% include docs/request-approval -%} {% include docs/merge-main -%}


***

### add-bottom-link

steps for adding bottom-link pages

If you are adding a link to the list at the bottom of the pages just above the footer you are probably adding a new page. You should follow the steps outlined [there](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Add-Content/add-page).

As a summary you will follow the usual steps to make a branch, make changes, get approval and merge but specifically you will need to edit the footer_nav block in _data/navigation.yml file to add the link. You can add a link for a page already on the site or a url that is offsite by doing that step and skipping the steps to add a new page.