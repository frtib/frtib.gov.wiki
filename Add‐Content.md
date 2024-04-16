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

***
### add-press-release
step for adding press releases

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Discussion" -%}

Adding a press release to the site is essentially performing the [Add File](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Add-Content/add-file) and [Update RR most recent](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Add-Content/reading-room-most-recent) tasks together.

The press release is usually a PDF file and you will store it in _pdf/reading-room/PressRel/ with a name of the format:

PR_YYYY-MM-DD_some_title_words.pdf

where YYYY, MM, and DD are numerics for the year, month, and day with leading zeros if needed. The some_title_words is a few underscore separated words to remind you what the press release is about. Remember this file name will be the default name when a user downloads it. The leading PR and dash separated date prefix is important for the organizing the files properly on the site as you add them. If the filename is wrong it may not show up on the site.

If you are adding the first press release of a new year there is an extra step. Say the current year is 2025 and you are adding the first press release for 2026. This means that _pages/reading-room/PressRel/index.md is currently showing 2025 press releases. You will need to duplicate last years press release *.md file (i.e. 2024 in this example) and change all the occurences of 2024 in the file to 2025. Do that then verify you are seeing all the 2025 press releases on the new page. Once that is done, edit _pages/reading-room/PressRel/index.md and change all the occurences fo 2025 to 2026. Then add to new 2026 press release as normal.

After adding the press release file to the site you will edit the _data/reading-room-files.yml file to add the button text as normal but for press releases we use the desc: field as a date value to display on the left of the file download button on the [press release](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/reading-room/press-releases) page. See the press release for an example. For consistency on the page the desc: is the date in US format: 03/04/2022.

The last step is to update the [Reading Room](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/reading-room) landing page to show this new, freshly added file as one of the [latest updates](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Add-Content/reading-room-most-recent). Of course, if this is an older press release that was missed and just getting added you wont do this step.

Check the reading room landing page and the press release landing page for the new file you added and then commit your changes for review and merging. {% include accordion/end-steps -%}

{% include docs/make-branch -%}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Copy the new file into it place in the _pdf/ folder" -%} See the discussion. The press release is usually a PDF file and you will store it in _pdf/reading-room/PressRel/ with a name of the format:

PR_YYYY-MM-DD_some_title_words.pdf {% include accordion/end-steps -%}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Verify the file is listed on the page" -%} On your localhost:4000 server view the page you are expecting to show your new file. If its there, you are done with this step. For a recent press release it should be here: [press release landing](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/reading-room/press-releases) {% include accordion/end-steps -%}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Edit data/reading-room-files.yml" -%} Edit _data/reading-room-files.yml and search for *PR* and add the file at the start of this area.

The entry looks something like this:

- name: PR_2022-06-01_MFW_Fact_Sheet_June_2022.pdf
  updated: June 6, 2022
  desc: 06/06/2022
  title: MFW Fact Sheet June 2022 [PDF]
Unlike other entries the desc: is required and should be the date the PR was released in the format above. {% include accordion/end-steps -%}

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Edit _pages/reading-room/index.md" -%} Review the discussion [here](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Add-Content/reading-room-most-recent) and edit the front matter of _pages/reading-room/index.md. There should be an entry under most_recent like the following. If there already is one, move it up to be the top since this new press release is the most recent addtion to the site. If the entry is not already there add it to the top and remove the lowest one to keep the count at the number of lastest updates we want to show on the page. The year in the line should match the current year, of course.

most_recent:
  - /reading-room/PressRel/PR_2022-
{% include accordion/end-steps -%}

{% include docs/short-end-steps -%}

***
### add-top-nav
step for adding top navigation

If you are adding a link to the list at the top of the pages just under the seal you are probably adding a new page. You should follow the steps outlined [there](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Add-Content/add-page).

As a summary you will follow the usual steps to make a branch, make changes, get approval and merge but specifically you will need to edit the top_navigation block in _data/navigation.yml file to add the link. You can add a link for a page already on the site or a url that is offsite by doing that step and skipping the steps to add a new page.

***
### reading-room-most-recent
steps for adding most recent in reading room

{% comment -%}###############################################################{% endcomment -%} {% include accordion/start-steps title="Discussion" expanded=true -%} On the reading room landing page there is a list of the last 4 updates in the reading room section. These are quick links to the 4 most recent changes in that section of the website.

When you add a new file to one of the subpages in the reading room section you should also edit the landing page to include one file from the area you just added a file while also removing the oldest in the list of four on the landing page. Of course, you only do this if the file you added is newer then the four files listed already. (You wouldn't do this is you are adding an older report or press release that was not released recently.)

The four most recent files list is controlled in the front matter of the reading room landing page: _pages/reading-room/index.md

The most_recent: has one line for each file to be listed and they will be listed in the order they are listed in the frontmatter. You can specify the file path and name of the file inside the _pdf/ folder but you only need to specify a unique prefix.

{% include accordion/end-steps -%}