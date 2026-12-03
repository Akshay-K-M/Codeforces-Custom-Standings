# Codeforces Custom Standings

Codeforces Custom Standings is a Chrome extension that adds a **College Standings** tab to Codeforces contests. Bookmark one or more colleges to see how their members placed in a live or past contest, and use the dropdown to switch between colleges.

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/codeforces-custom-standin/icekgcpmjoielpcldckceojpomgocdll) · [Codeforces announcement and walkthrough](https://codeforces.com/blog/entry/147987)

## How to use it

1. Install the extension and sign in to Codeforces.
2. Open a college's organization ratings page, such as [IIIT Bangalore](https://codeforces.com/ratings/organization/1795), and check **Bookmark this college**. Repeat for any other colleges you want to follow.
3. Open a contest's **Standings** page and click **College Standings**. The first bookmarked college is the default. Initial setup may take a moment while the extension populates the list. Reload the standings page if the tab has yet to appear.
4. Use the **College** dropdown on the filtered standings page to switch between bookmarked colleges whose lists have been set up. To remove a bookmark, uncheck it on the college's organization page.

## How it works

The extension uses JavaScript content scripts registered in the Chrome Manifest V3 [manifest](manifest.json). It runs in the browser and sends requests directly to Codeforces.

1. The [bookmark script](scripts/bookmarkScript.js) adds the checkbox to organization ratings pages and saves the selection in Chrome.
2. The [list script](scripts/collegeListScript.js) finds or creates a Codeforces user list named `organization-<orgId>` in your account. It reads the organization's ratings pages in order and submits up to 1,000 top-rated handles to the list. It checks for new bookmarks or lists older than 24 hours on Codeforces page loads and when bookmarks change.
3. The [tab](scripts/collegeButtonScript.js) and [dropdown](scripts/collegeDropDownScript.js) open `/contest/<contestId>/standings?list=<listId>`. Codeforces applies the list filter and renders the standings.

| Where | What is stored |
| --- | --- |
| `chrome.storage.local` in the current Chrome profile | `bookmarkedColleges` holds each organization's ID, name, Codeforces list ID, and last successful refresh timestamp. `defaultCollegeOrgId` and `defaultCollegeListId` tell the tab which college to open first. |
| Your [Codeforces user lists](https://codeforces.com/lists) | Each `organization-<orgId>` list holds the handles Codeforces uses to filter the standings. Unchecking a bookmark removes it from the extension's local settings. The Codeforces list stays in your account. |

Refreshes add handles to the existing list. Handles that drop out of the organization's ratings can therefore remain in that list.

## Load from source

Download or clone this repository, open `chrome://extensions`, turn on **Developer mode**, and click **Load unpacked**. Select the folder containing `manifest.json`. [Chrome's unpacked extension guide](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked)
