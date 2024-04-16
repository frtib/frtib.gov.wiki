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

***

### add-file

steps for adding files

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Discussion" -%}

When the task is to add a file to an existing page on the website you start by considering where that page is. The page files (*.md) for pages linked in the footer on the site are all located in _pages/bottom-links/* in a subdirectory with a name indicative of the link in the footer section. The files listed on those pages are in subfolders of _pdf/.

The *.md files for the reading room area of the site are all in _pages/reading-room/ and the files on those pages go in _pdf/reading-room/ subdirectories.

The other pages linked from the topnav have their *.md files in _pages and their files in _pdf/ sudirectories.

For most of the pages there is a call to a component (file-list) in the _includes/ folder that will list all the files in a _pdf/ subdirectory as buttons on the page. These file lists are contained in accordions with only the most recent file in the _pdf/ subdirectory above the accordion (also using the file-list component with a count=1 argument). The component works by listing all the files in the specificed _pdf/ location in reverse order by filename. The component works by specifying the prefix of the path to the files and a new file will be included in a list if its full path prefix is the same as the files around it. See this [note](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Notes/file-list) for more detail.

For a few individual files on the site they are added to a page using the button-link component. Again the files are still put in a logical place inside of _pdf/, but the component expects the full path/name to the file.

The meeting minutes attachments always go into the pdf/ (not _pdf/) folder as discussed [here](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Add-Content/add-meeting-minutes) in subfolders based on year/month of the meeting.

This page assumes you are adding a file into a list of file on a page that is already in place. {% include accordion/end-steps -%}

{% include docs/make-branch -%}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Copy the new file into it place in the _pdf/ folder" -%} See the discussion. The file should be place into a subfolder of _pdf/ corresponding to the page the file is listed on. {% include accordion/end-steps -%}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Verify the file is listed on the page" -%} On your localhost:4000 server view the page you are expecting to show your new file. If its there, you are done with this step.

If the new file is not showing on the page you will need to edit the *.md file for the page and alter or add the call to the file-list component. This [page](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Notes/file-list) explains how the file-list component works and will help you understand how to edit the call on the page to make your file show properly. {% include accordion/end-steps -%}

{% include docs/edit-rr-yml -%}

{% include docs/short-end-steps -%}