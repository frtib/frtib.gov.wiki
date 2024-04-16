How to add content to the website.

## add bottom link

steps for {{page.title}}
{% assign accStep = 0 -%}
{{page.description}}

If you are adding a link to the list at the bottom of the pages just above the footer you are probably adding a new page. You should follow the steps outlined [there](https://github.com/frtib/frtib.gov/blob/frtib-documentation-dav/_docs/Add-Content/%7B%7Bsite.baseurl%7D%7D/docs/Add-Content/add-page).

As a summary you will follow the usual steps to make a branch, make changes, get approval and merge but specifically you will need to edit the footer_nav block in _data/navigation.yml file to add the link. You can add a link for a page already on the site or a url that is offsite by doing that step and skipping the steps to add a new page.