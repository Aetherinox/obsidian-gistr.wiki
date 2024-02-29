<p align="center"><img src="https://raw.githubusercontent.com/Aetherinox/obsidian-gistr/main/Docs/images/banner.png" width="860"></p>

<div align="center">

![Version](https://img.shields.io/github/v/tag/Aetherinox/obsidian-gistr?logo=GitHub&label=version&color=ba5225) ![Downloads](https://img.shields.io/github/downloads/Aetherinox/obsidian-gistr/total) ![Repo Size](https://img.shields.io/github/repo-size/Aetherinox/obsidian-gistr?label=size&color=59702a) ![Last Commit)](https://img.shields.io/github/last-commit/Aetherinox/obsidian-gistr?color=b43bcc)

</div>

<br />

---

<br />

# Summary <!-- omit from toc -->

- [Usage](#usage)
  - [Github](#github)
  - [OpenGist](#opengist)
- [Settings](#settings)
    - [Global](#global)
    - [OpenGist](#opengist-1)
    - [Github](#github-1)
    - [Support](#support)

<br />

---

<br />

# Usage
Gistr makes use of Obsidian codeblocks for fetching gist information and displaying it within your note.

<br />

This plugin supports the following services for gist snippets:

- [Github Gist](https://gist.github.com)
- [OpenGist](https://github.com/thomiceli/opengist) (self-hosted)

<br />

Gistr makes use of Obsidian codeblocks for fetching gist information and displaying it within your note.

<br />

The default keyword trigger is `gistr`, which can be utilized in the following manner:

````
```gistr
subdomain.domain.com/Username/Gist_ID
```
````

<br />

---

<br />

## Github
To embed [Github gists](https://gist.github.com) into your notes, utilize the following:

<br />

````
```gistr
gist.github.com/Username/Gist_ID
```
````

<br />

<p align="center"><img style="width: 65%;text-align: center;border: 1px solid #353535;" src="https://github.com/Aetherinox/obsidian-gistr/assets/118329232/953ee74d-5755-42d6-a2fb-fd9e2ecb107b"></p>

<br />

This plugin allows for flexability when it comes to the link you provide. The following two URLs are acceptable:

````
```gistr
gist.github.com/Username/Gist_ID
https://gist.github.com/Username/Gist_ID
```
````

<br />

---

<br />

## OpenGist
[OpenGist](https://github.com/thomiceli/opengist) is a self-hosted solution that works in a similar manner to Github Gists, but with the added bonus that you control the entire site. It is great for private gist hosting, and also supports other users being able to register on your site and host their own gists. It also includes its own API, and is compatible with [Github CLI (command-line)](https://cli.github.com/)

<br />

This wiki will not go into detailed instructions on how to install and configure an OpenGist server, however, you can use the buttons below for a very detailed set of instructions for getting started with your own self-hosted gist solution.

<br />

OpenGist currently supports hosting your own gist server on
- Windows
- MacOS
- Linux

<br />

<div align="center">

[![OG-Demo](https://img.shields.io/badge/%20-%20Try%20%20OpenGist%20Demo-%20%236c2368?style=for-the-badge&logo=github&logoColor=FFFFFF)](https://demo.opengist.io/all)
[![OG-Download](https://img.shields.io/badge/%20-%20Download%20OpenGist-%20%23de2343?style=for-the-badge&logo=github&logoColor=FFFFFF)](https://github.com/thomiceli/opengist/releases)
[![OG-Docs](https://img.shields.io/badge/%20-%20View%20%20OpenGist%20Docs-%20%23296ca7?style=for-the-badge&logo=github&logoColor=FFFFFF)](https://github.com/thomiceli/opengist/blob/master/docs/index.md)

</div>

<br />

After you have your OpenGist server operational, you can start creating your own Gists.
Head over to your OpenGist website and create your first gist:

<br />

<p align="center"><img style="width: 65%;text-align: center;border: 1px solid #353535;" src="https://github.com/Aetherinox/obsidian-gistr/assets/118329232/05f90c0b-4904-43f7-afe0-0080dd85bd54"></p>

<br />

After your gist is created, return to your Obsidian note and add a new gistr codeblock:

````
```gistr
https://gist.yourdomain.com/Username/Gist_ID
```
````

<br />

<p align="center"><img style="width: 65%;text-align: center;border: 1px solid #353535;" src="https://github.com/Aetherinox/obsidian-gistr/assets/118329232/6481caed-6fdd-46e9-bce5-6b7296536ea1"></p>

<br />

OpenGist also supports switching over to a **Dark Theme**:

<sup>( see [Settings](#settings) section for enabling dark theme )</sup>

<br />

<p align="center"><img style="width: 65%;text-align: center;border: 1px solid #353535;" src="https://github.com/Aetherinox/obsidian-gistr/assets/118329232/d18bd618-dc5d-41a2-bc21-420748dd7985"></p>

<br />

OpenGist supports the ability to set a specific theme for a particular gist snippet, and will override whatever theme you have currently specified. You may set the theme of a specific Opengist snippet by appending `#themename` to the end of your URL.

<br />

```
https://gist.yourdomain.com/Username/Gist_ID#light
https://gist.yourdomain.com/Username/Gist_ID#dark
```

<br />

<p align="center"><img style="width: 65%;text-align: center;border: 1px solid #353535;" src="https://github.com/Aetherinox/obsidian-gistr/assets/118329232/89283b6f-474c-40c5-b008-2966f506e9e1"></p>

<br />

---

<br />

# Settings
The settings for this plugin can be accessed like other plugins.

- Open **Obsidian Settings** ⚙️ interface
- Select **Community Plugins** in left menu
- Locate `Gistr` plugin, and click **Settings** ⚙️ icon

<br />

<p align="center"><img style="width: 65%;text-align: center;border: 1px solid #353535;" src="https://github.com/Aetherinox/obsidian-gistr/assets/118329232/fa8df828-b18c-47fe-a45f-1b944872e3d6"></p>

<br />

Each service is broken up into categories. Click the dropdown category you wish to view settings for.

<br />

> [!NOTE] Github Settings
> Currently, settings for Github are limited, however, in a future version, customization settings will be added so that you can modify how your Github Gists appear in your notes.

<br />

---

<br />

### Global
These are generic settings that do not belong to a specific category.

<br />

| Setting | Description |
| --- | --- |
| `Trigger Keyword` | This is the phrase to use when initializing a new gist codeblock. If you change this value, you must go through your notes and also change to the new keyword. |

<br /><br />

### OpenGist
Opengist specific settings

<br />

| Setting | Description |
| --- | --- |
| `Codeblock Background (Light)` | This will override OpenGist's default codeblock background color when using the **Light Theme**|
| `Codeblock Background (Dark)` | This will override OpenGist's default codeblock background color when using the **Dark Theme**|
| `Scrollbar track color (Light)` | Override OpenGist's default scrollbar for the light theme |
| `Scrollbar track color (Dark)` | Override OpenGist's default scrollbar for the dark theme |
| `Padding: Top` | The padding to add between the top of the codeblock which displays note settings, and the gist text itself.|
| `Padding: Bottom` | The padding to add between the text of a gist and the scrollbar that appears at the bottom.|
| `Color Theme` | Theme to use with OpenGist codeblocks |
| `Custom CSS` | Override the default CSS for OpenGist snippets. |

<br /><br />

### Github
Github Gist specific settings

<br />

| Setting | Description |
| --- | --- |
| `Custom CSS` | Override the default CSS for OpenGist snippets. |

<br /><br />

### Support
Useful buttons and links associated to the plugin, including quick-links to OpenGist and Github resources.

<br />

| Setting | Description |
| --- | --- |
| `Getting Started` | Displays a helpful dialog with how to use Gistr |
| `Plugin Repo` | Brings you to the Gistr repo in your browser |
| `Plugin Vault` | Brings you to a demo vault that you can download and try. The vault shows how to use this plugin in various different ways|
| `OpenGist: Download` | Github Repo for downloading the files to start an OpenGist server |
| `OpenGist: Docs` | Documentation for installing and configuring OpenGist |
| `OpenGist: Demo` | View the OpenGist demo site |
| `Github: Gist` | Brings you to the homepage for creating a Github Gist in your browser |


<br />

<br /><br />

<div align="center">

**[`^        back to top        ^`](#summary-)**

</div>

<br /><br />