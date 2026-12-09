---
source_path: "/en/repositories/working-with-files/using-files/downloading-files-from-github"
title: "Downloading files from GitHub"
intro: "Learn how to download files from GitHub, and understand the difference between downloading, cloning, and forking."
product: "Repositories"
document_type: "article"
breadcrumbs:
  - title: "Repositories"
    href: "/en/repositories"
  - title: "Work with files"
    href: "/en/repositories/working-with-files"
  - title: "Using files"
    href: "/en/repositories/working-with-files/using-files"
  - title: "Download files"
    href: "/en/repositories/working-with-files/using-files/downloading-files-from-github"
---

# Downloading files from GitHub

Learn how to download files from GitHub, and understand the difference between downloading, cloning, and forking.

## Introduction

GitHub.com is home to millions of open-source software projects, that you can copy, customize, and use for your own purposes.

There are different ways to get a copy of a repository's files on GitHub. You can:

* **Download** a snapshot of a repository's files as a zip file, a single file, or a release asset to your own (local) computer.
* **Clone** a repository to your local computer using Git.
* **Fork** a repository to create a new repository on GitHub.

Each of these methods has its own use case, which we'll explain in the next section.

This article focuses on downloading files to your local computer. For example, if you've found some interesting content in a repository on GitHub, downloading is a simple way to get a copy of the content, without using Git or applying version control.

Choose the section that matches what you want to download:

* **All of a repository's files**: See [Downloading a repository's files](#downloading-a-repositorys-files).
* **One file**: See [Downloading a single file](#downloading-a-single-file).
* **An application, installer, or other file attached to a release**: See [Downloading release assets](#downloading-release-assets).

### Understanding the differences between downloading, cloning, and forking

| Term     | Definition                                                                                                                                                 | Use case                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Download | To save a snapshot of a repository's files to your local computer.                                                                                         | You want to use or customize the content of the files, but you're not interested in applying version control.                                                                                                                                                                                                                                                                                                                    |
| Clone    | To make a full copy of a repository's data, including all versions of every file and folder.                                                               | You want to work on a full copy of the repository on your local computer, using Git to track and manage your changes. You likely intend to sync these locally-made changes with the GitHub-hosted repository. For more information, see [Cloning a repository](/en/repositories/creating-and-managing-repositories/cloning-a-repository).                                                                                        |
| Fork     | To create a new repository on GitHub, linked to your personal account, that shares code and visibility settings with the original ("upstream") repository. | You want to use the original repository's data as a basis for your own project on GitHub. Or, you want to use the fork to propose changes to the original ("upstream") repository. After forking the repository, you still might want to clone the repository, so that you can work on the changes on your local computer. For more information, see [Fork a repository](/en/pull-requests/how-tos/work-with-forks/fork-a-repo). |

## Downloading a repository's files

For the tutorial, we'll use a demo repository ([octocat/Spoon-Knife](https://github.com/octocat/Spoon-Knife)).

1. Navigate to [octocat/Spoon-Knife](https://github.com/octocat/Spoon-Knife).
2. Above the list of files, click **<svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-code" aria-label="code" role="img"><path d="m11.28 3.22 4.25 4.25a.75.75 0 0 1 0 1.06l-4.25 4.25a.749.749 0 0 1-1.275-.326.749.749 0 0 1 .215-.734L13.94 8l-3.72-3.72a.749.749 0 0 1 .326-1.275.749.749 0 0 1 .734.215Zm-6.56 0a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042L2.06 8l3.72 3.72a.749.749 0 0 1-.326 1.275.749.749 0 0 1-.734-.215L.47 8.53a.75.75 0 0 1 0-1.06Z"></path></svg> Code**.

   ![Screenshot of the list of files on the landing page of a repository. The "Code" button is highlighted with a dark orange outline.](/assets/images/help/repository/code-button.png)
3. Click **<svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-file-zip" aria-label="file-zip" role="img"><path d="M3.5 1.75v11.5c0 .09.048.173.126.217a.75.75 0 0 1-.752 1.298A1.748 1.748 0 0 1 2 13.25V1.75C2 .784 2.784 0 3.75 0h5.586c.464 0 .909.185 1.237.513l2.914 2.914c.329.328.513.773.513 1.237v8.586A1.75 1.75 0 0 1 12.25 15h-.5a.75.75 0 0 1 0-1.5h.5a.25.25 0 0 0 .25-.25V4.664a.25.25 0 0 0-.073-.177L9.513 1.573a.25.25 0 0 0-.177-.073H7.25a.75.75 0 0 1 0 1.5h-.5a.75.75 0 0 1 0-1.5h-3a.25.25 0 0 0-.25.25Zm3.75 8.75h.5c.966 0 1.75.784 1.75 1.75v3a.75.75 0 0 1-.75.75h-2.5a.75.75 0 0 1-.75-.75v-3c0-.966.784-1.75 1.75-1.75ZM6 5.25a.75.75 0 0 1 .75-.75h.5a.75.75 0 0 1 0 1.5h-.5A.75.75 0 0 1 6 5.25Zm.75 2.25h.5a.75.75 0 0 1 0 1.5h-.5a.75.75 0 0 1 0-1.5ZM8 6.75A.75.75 0 0 1 8.75 6h.5a.75.75 0 0 1 0 1.5h-.5A.75.75 0 0 1 8 6.75ZM8.75 3h.5a.75.75 0 0 1 0 1.5h-.5a.75.75 0 0 1 0-1.5ZM8 9.75A.75.75 0 0 1 8.75 9h.5a.75.75 0 0 1 0 1.5h-.5A.75.75 0 0 1 8 9.75Zm-1 2.5v2.25h1v-2.25a.25.25 0 0 0-.25-.25h-.5a.25.25 0 0 0-.25.25Z"></path></svg> Download ZIP**.

You now have a copy of the repository's files saved as a zip file on your local computer. You can edit and customize the files for your own purposes.

## Downloading a single file

If you only need one file, you can download it without downloading the rest of the repository.

1. On GitHub, navigate to the main page of the repository.
2. In the list of files, click the file you want to download.
3. In the upper-right corner of the file view, click **<svg version="1.1" width="16" height="16" viewBox="0 0 16 16" class="octicon octicon-download" aria-label="Download raw file" role="img"><path d="M2.75 14A1.75 1.75 0 0 1 1 12.25v-2.5a.75.75 0 0 1 1.5 0v2.5c0 .138.112.25.25.25h10.5a.25.25 0 0 0 .25-.25v-2.5a.75.75 0 0 1 1.5 0v2.5A1.75 1.75 0 0 1 13.25 14Z"></path><path d="M7.25 7.689V2a.75.75 0 0 1 1.5 0v5.689l1.97-1.969a.749.749 0 1 1 1.06 1.06l-3.25 3.25a.749.749 0 0 1-1.06 0L4.22 6.78a.749.749 0 1 1 1.06-1.06l1.97 1.969Z"></path></svg>**.

## Downloading release assets

Many projects publish applications, installers, and other files as assets on a release. If a project's README tells you to download the latest version of its software, look for it on the project's releases page.

If you don't see **Releases**, check the repository's README for download or installation instructions.

1. On GitHub, navigate to the main page of the repository.
2. To the right of the list of files, click **Releases**.

   ![Screenshot of the main page of a repository. A link, labeled "Releases", is highlighted with an orange outline.](/assets/images/help/releases/release-link.png)
3. Find the release you want to download. The most recent release is usually at the top of the page.
4. Scroll down to the "Assets" section of the release. If the section is collapsed, click **Assets** to expand it.
5. Click the name of the file you want to download.

If a release only includes **Source code (zip)** and **Source code (tar.gz)** files, the project hasn't attached any other assets to the release. For more information about source code files, see [Downloading source code archives](/en/repositories/working-with-files/using-files/downloading-source-code-archives).
