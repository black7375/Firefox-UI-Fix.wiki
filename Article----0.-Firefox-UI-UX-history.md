The history of Firefox UI is important because my project compensates for the shortcomings of this Proton UI and inherits the strengths of the existing Firefox UIs.

It's also one of the ways to prevent divisions in the community, given that there have been forks every time the UI changes big.

## Early (v1 ~ v3)
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/141683937-ae564033-fbb8-4b7a-9fff-4b3fe3fd388b.png" alt="Phoenix" />
  <div align="center">Phoenix(2002, 09) returns from the ashes following Netscape's maintenance [<a href="https://en.wikipedia.org/wiki/Firefox_early_version_history">Firefox early version history</a>]</div>
</p>

Big orange buttons stand out.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/141685010-e7804ca8-abb8-4bad-aa81-a4fb29f2ef08.png" alt="Firefox v1~v3" />
  <div align="center">Firefox v1(2004.11), v2(2006.10), v3(2008.6) [<a href="https://micheljansen.org/blog/entry/1076">The Importance and Problems of Autoupdate</a>]</div>
</p>

v1~v3 are classic UI that we remember when we were in the early 2000s.<br/>
There are colors in the icon, and abstraction is not achieved.

It was similar to Internet Explorer 6.
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/141685183-fc98a7d8-4dc8-4cca-84a7-349c267c19b3.png" alt="Internet Explorer 6" />
  <div align="center">Internet Explorer 6(2021, 08) [<a href="https://www.reddit.com/r/nostalgia/comments/5n1xlg/internet_explorer_6_despite_how_bad_this_browser/">Internet Explorer 6... Despite how bad this browser was, its layout gives me a nostalgic feeling of surfing the web at a young age...</a>]</div>
</p>

### Features

- Clear as the icons do only one thing
- Unique color for each icon

### Limits

- Not fused with OS UI
- UI height
- Contrary to the modern interface philosophy as there is no abstraction
- Inconsistent icon size and texture

### Explanation

Interface issues in 3.0 are well documented in [3.0 Windows Default Theme Issues](https://wiki.mozilla.org/Firefox/3.0_Windows_Default_Theme_Issues).

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/141686499-094ec6e5-eb5c-4fdb-8a60-5cacfcec3667.png" alt="Internet Explorer 7"/>
  <img src="https://user-images.githubusercontent.com/25581533/141686755-4f02a242-995a-4d0f-919a-dc10059bc692.png" alt="Chrome"/>
  <img src="https://user-images.githubusercontent.com/25581533/141687681-41c5f4b6-c67e-4b98-8164-7ce5ce2d1563.png" alt="Firefox v3.5"/>
  <div align="center">Internet Explorer 7, Chrome, Firefox v3.5 [<a href="https://it.wikipedia.org/wiki/Windows_Internet_Explorer_7">wikipedia</a>]</div>
</p>

As you can see,
- Menu bar takes up space
- Not compatible with Aero Glass
- Complex toolbar structure

Problems like this were scattered.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/141688118-9742c5c0-019f-470e-938b-7301ab6a6dab.png" alt="UI height comparison"/>
  <div align="center">UI height comparison</div>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/141990495-95f16245-42b2-4423-bf6c-bc2b91f79f81.png" alt="Complex structure"/>
  <div align="center">Complex structure</div>
</p>

### Related Fork

A fork that still retains the UI from this time is [SeaMonkey](https://www.seamonkey-project.org/), which forked to keep Mozilla suite features like mail, newsgroups and feeds, and IRC chat.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/141995106-fe0563ea-4ce6-4b3d-ab42-a6a0148e0fdc.png" alt="SeaMonkey"/>
  <div align="center">SeaMonkey</div>
</p>

## Classic (v4, 2016.10)

Thus, v4.0 was released after a [large-scale UI reconstruction project](https://wiki.mozilla.org/Firefox/Projects/New_Theme) was launched!!<br/>
It is the longest-lived UI and loved by many people.<br/>
Commonly called a `Classic theme`.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/141997084-570bf0a6-fc77-483f-abd3-fd68afc00672.png" alt="Firefox Classic"/>
  <div align="center">Firefox Classic</div>
</p>

### Features

- Orange app button at the top left like the symbol
- Calmer tone
- Win7 Aero Glass support
- Stop / Reload / Go with one button
- Tab moved to the top

### Limits

- Unfamiliar interface with large-scale changes

### Explanation

The most encouraging thing in the Classic UI is the design of the app button.<br/>
The existing menu bar serves to include all menus that are difficult to include in the basic UI, occupies a considerable amount of space and is difficult to explore with submenus.

Unlike Safari and Chrome, where all menu items were divided into individual pages or tool buttons, they were pushed into the app button, preserving the configuration of the existing menu bar as much as possible, while supplementing the shortcomings.

- Less complex
- Takes up less space
- Matches the UI of Windows
- Organize and [clean up menu groups](https://wiki.mozilla.org/Menu_cleanup)

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/142013028-cf188e20-ad4b-46ed-9ff9-6b4f1875c946.png" alt="App menu"/>
  <div align="center">App menu, a great composition that it won't be a problem to stay until 2021. [<a href="https://www.solveyourtech.com/how-display-menu-bar-firefox/">How to Display the Menu Bar in Firefox</a>]</div>
</p>

Also, like general Firefox (orange), privacy mode (purple), and nightly (blue), the color changed depending on the program status or distribution channel, and it served as an identity, so we can judge that it was good for branding.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/142014604-40f0c1d9-7c28-485e-bc6d-903c2cfb63a4.png" alt="Purple app menu"/>
  <div align="center">Purple app menu in private mode. [<a href="https://mashtips.com/private-browsing-mozilla-firefox/">How to turn on private browsing in Mozilla Firefox?</a>]</div>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/142014872-91ef57bd-c74d-421d-88bf-0840e428165e.png" alt="Blue app menu"/>
  <div align="center">Blue app menu button for Nightly channel [<a href="https://aris-at-mozilla.blogspot.com/2013/08/optimize-australis-ui-4-icons-text-mode.html">Modifiy Australis UI #4 - icons + text mode</a>]</div>
</p>

It's very symbolic, but it's well designed, so if `userChromeJS` is introduced in the future, I definitely want to create an option to restore the app menu button (no menu bar - menu bar - menu button).

However, I plan to take some of the advantages of a modern UI and design it in a way that makes the most of the space with the mega dropdown, and maximizes the responsiveness / space utilization of the menu through a slope-based  approach like Amazon.

![image](https://user-images.githubusercontent.com/25581533/142016229-403e841b-8668-4a30-b60c-6e29a8921c99.png)
Amazon's mega drop menu [Breaking down Amazon’s mega dropdown](https://bjk5.com/post/44698559168/breaking-down-amazons-mega-dropdown)

The second most important change is the introduction of UI abstractions and systematic interactions.
The `Stop` / `Go` / `Reload` buttons on the URL bar are combined into one, so that `Go` when entering an address, `Stop` during loading, and `Reload` button after loading are displayed for simplicity.
And the interaction has been changed to be systematic when hovering or clicking.

![image](https://user-images.githubusercontent.com/25581533/142017092-d32d22cd-a4e1-4feb-8d6f-e4767db2d54a.png)
Each line has a normal, hover, and pressed state.

In addition, you can see that mozilla have worked hard to provide a UI optimized for [Windows](https://wiki.mozilla.org/Firefox/Projects/New_Theme/Windows), [Linux](https://wiki.mozilla.org/Firefox/Projects/New_Theme/Linux), and [Mac](https://wiki.mozilla.org/Firefox/Projects/New_Theme/Mac).

### Related Fork

![image](https://user-images.githubusercontent.com/25581533/142018099-8d7aa979-1221-43c5-9db8-0971673993bd.png)

A fork that retains the Classic UI well is [Pale Moon](https://www.palemoon.org/).

## Australis (v29, 2014.04)

[Australis](https://wiki.mozilla.org/Firefox/Features/Theme_Refinement_and_Evolution_(Australis)), which had a lot of likes and dislikes compared to Proton UI.
It was a change that put [a lot of effort](https://web.archive.org/web/20141205032421/https://blog.mozilla.org/ux/2013/12/whywhatiswhere/) into simplicity.

![image](https://user-images.githubusercontent.com/25581533/142030775-2ffdb6dc-b360-4e32-b736-7a69b937503d.png)

Linux, Mac, Windows’s Firefox [Firefox and Flux: A New, Beautiful Browser is Coming](http://www.donotlick.com/2014/04/28/firefox-and-flux-a-new-beautiful-browser-is-coming/)

### Features

- Curved Tab
- Drag & Drop customizing UI
- Change settings UI pop-up to contents(tab) format
- Animation

### Limits

- Panel UI that looks like a tablet
- Remove status bar

### Explanation

The Firefox team wanted it to feel fast and soft.

![image](https://user-images.githubusercontent.com/25581533/142246746-dba85c1e-b835-459c-9865-0bd365147e8b.png)
concept sketch [(Re)Designing Firefox](https://web.archive.org/web/20141204034903/http://blog.mozilla.org/ux/2014/05/redesigning-firefox/)

Currently (2021), the UI with rounding is a trend (Apple Bigsur, Microsoft Fluent, Google Material You), so the decision to make it feel soft seems good.

![image](https://user-images.githubusercontent.com/25581533/142249531-c9143a2e-8552-4ee8-bd2a-3944f123a204.png)
![image](https://user-images.githubusercontent.com/25581533/142248648-3b018d2a-4878-40e0-a0b0-7eab729f5303.png)
Soft, streamlined UI. [Firefox User-Experience Toronto Workweek](https://www.slideshare.net/madhava/ux-overview-fxworkweekapril2012)

The overall menu layout was done using [heatmaps](https://web.archive.org/web/20141205033403/http://blog.mozilla.org/ux/2012/06/firefox-heatmap-study-2012-results-are-in/).
It may be difficult to maintain the design balance due to the slightly different sizes, but it has been carefully designed to minimize side effects.


![image](https://user-images.githubusercontent.com/25581533/142251517-b7df25b3-09d0-4115-86fe-4b72dce3ba0c.png)
![image](https://user-images.githubusercontent.com/25581533/142251648-bd1d3d89-d1f0-4e59-a370-9adc35e6898c.png)
![image](https://user-images.githubusercontent.com/25581533/142251698-32200a19-e57a-4ff4-b43a-8697cbbdd62a.png)

- [Windows](https://web.archive.org/web/20130828133805/http://people.mozilla.com/~shorlander/files/australis-designSpecs/australis-designSpecs-windows7-mainWindow.html)
- [Linux](https://web.archive.org/web/20130828174132/http://people.mozilla.com/~shorlander/files/australis-designSpecs/australis-designSpecs-linux-mainWindow.html)
- [Mac](https://web.archive.org/web/20130828131326/http://people.mozilla.com/~shorlander/files/australis-designSpecs/australis-designSpecs-osx-mainWindow.html)

Also called light theme, an API is provided to set the color and background of the main menu, making customization easier.
![image](https://user-images.githubusercontent.com/25581533/142252476-39c69c21-f202-4929-9f27-3b363575afd5.png)
A light theme that can include a background image

The customizable UI that allows you to freely arrange functions on panels and toolbars by drag and drop is a huge advantage compared to other browsers that are still difficult to customize.

![image](https://user-images.githubusercontent.com/25581533/142252693-caf7fd2b-5e71-4295-9b2e-f115b1f455ca.png)
Drag & Drop customizing UI

You can also see the panel UI (pop-up of the hamburger menu), which has been greatly divided between likes and dislikes.
I've heard a lot of people say it's like a tablet, but in fact, the Firefox team's intention was also an ambitious decision to move away from existing PCs (Windows, Linux, Mac) and have continuity with mobile (Android phones and tablets, Windows 8 Metro UI, Firefox OS).

In the end, the goal was a failure in that there were many different likes and dislikes.
![image](https://user-images.githubusercontent.com/25581533/142254349-c87f2b3d-a080-4d89-b8b2-b052cb8fef38.png)
![image](https://user-images.githubusercontent.com/25581533/142255779-036c1242-9809-44f8-bc15-5e3dbb4c7776.png)
Consider multi platform

Another notable change is the Settings UI.
In the existing Firefox, the following nightmare unfolded when the setting screen was configured in a pop-up method and new functions were added.

![image](https://user-images.githubusercontent.com/25581533/142256597-5e5b8e76-ce3d-4aa0-9545-038b488f8204.png)
Settings popup UI [Firefox’s Redesigned Preferences Feel More like the Web](http://www.donotlick.com/2014/05/20/firefoxs-redesigned-preferences-feel-more-like-the-web/)

However, with the creation of a content-based UI that manages tabs,

![image](https://user-images.githubusercontent.com/25581533/142256908-b23f9aff-20c5-48e7-98f0-e33728f71be1.png)
Contents based Setting UI

improvements have been made in various aspects.
- Consistency between devices/OS: can be displayed with a similar interface whether it is PC or mobile
- Manage as tabs: Shows as tabs, eliminating the need to find and manage separate windows and increase consistency with the web
- Functional: Larger than a pop-up window, so more content can be displayed and less functional limitations.

Parts where you can feel other details
![image](https://user-images.githubusercontent.com/25581533/142257159-5ce04e6a-d4a2-4647-a6ca-8e1c69e31a85.png)
- Go forward only when it is possible to go forward.
- Download button is available only when there is a download
- Combine Bookmarks and Bookmarks menu

![image](https://user-images.githubusercontent.com/25581533/142257767-735b3173-a8a1-4fb4-812c-f0fdcaf89f3f.gif)
Bookmark animation

### Related Fork

There is a fork browser called [Basilisk](https://www.basilisk-browser.org).
![image](https://user-images.githubusercontent.com/25581533/142258017-3f02c893-3c1d-48a8-85d1-c47bef722b41.png)
Basilisk's customization UI

## Photon (v57, 2017)

[Photon](https://design.firefox.com/photon/) was a generally well-received update to the UI that was used until June of this year(2021), when Proton appeared.

![image](https://user-images.githubusercontent.com/25581533/142758178-779ce57d-67b0-4ab8-a9ea-76a10f902744.png)

### Features

- Components: List based panel and page actions, library menu
- Animation: Add animation to actions of buttons, tabs, panels, etc.
- Visual redesign: tabs, icons, density, etc.
- Performance: improved initialization, synchronization reflow, etc.

### Limits

- It looks a bit complicated
- Only light weight themes are allowed.

### Explanation

For a visual redesign, the tab shape has been changed to a right angle, and the icon has been changed from PNG to SVG based.
![image](https://user-images.githubusercontent.com/25581533/142760037-80328576-4bb3-40df-b317-1fbbaa6831bf.png)

Grid type panels, which many people hated, have been changed to list format.
![image](https://user-images.githubusercontent.com/25581533/142758687-75c23b45-6052-4b21-8a0d-055c27ffdb8e.png)
List panel on Windows 10 and Mac [Photon Engineering Newsletter](https://dolske.wordpress.com/category/photonupdate/)

The page action menu was an element that could keep the address bar neat and customizable.
![image](https://user-images.githubusercontent.com/25581533/142759329-b30a3c8c-809d-4e58-a4dc-f41109a3b163.png)
Page action menu

As for the combined bookmark menu, a library menu that bundles several things at once has appeared.
![image](https://user-images.githubusercontent.com/25581533/142759364-4160beed-8266-4147-8f77-d6f67feed359.png)
Libray button

When the Photon design is adopted, the point of differentiation from other browsers is the animation.
The [cubic curve values](https://cubic-bezier.com/#.07,.95,0,1) ​​show that it is designed to stand out and be responsive, and it takes full advantage of the compositor with the [SVG filmstrip technique](https://msuja.ws/svg.html).

![img](https://user-images.githubusercontent.com/25581533/142759948-92eba78f-ede4-453c-9532-7f4b63ac5860.gif)
![img](https://user-images.githubusercontent.com/25581533/142759912-62d4f13d-8ce2-4356-98fd-073555b684db.gif)
Overflow menu and reload button Download Start / Progress / End

![img](https://user-images.githubusercontent.com/25581533/142759840-f946de55-b50e-4688-a249-00a40bd80e8b.gif)
Bookmark / Pocket / Overflow Animation

Tab loading indicator that differentiates it from other browsers

![img](https://user-images.githubusercontent.com/25581533/142760874-d7f7d268-6946-499c-b800-706261701fe7.gif)
Photon

![img](https://user-images.githubusercontent.com/25581533/142760891-4c75317c-cad7-4554-88a1-f700b474c0d0.gif)
Chrome
![img](https://user-images.githubusercontent.com/25581533/142760899-bf794f31-c635-4214-8ed8-325e9e11ed64.gif)
Edge
![img](https://user-images.githubusercontent.com/25581533/142760930-c006bcb0-a671-4e5e-a737-4ab7a99d9482.gif)
Baslisk
![img](https://user-images.githubusercontent.com/25581533/142760948-67e336c7-dd22-4770-8de0-af69f343c6b6.gif)
Whale

Personally, I love fullscreen animations in Firefox.
Clear and soft

![img](https://user-images.githubusercontent.com/25581533/142761178-4cc08b55-091c-450c-a217-e44410dff828.gif)
Photon
![img](https://user-images.githubusercontent.com/25581533/142761186-44db30e0-9216-4ccd-b079-02bdaeda675f.gif)
Chrome
![img](https://user-images.githubusercontent.com/25581533/142761222-071c6750-5b5b-414d-955e-3a7a95e198be.gif)
Edge
![img](https://user-images.githubusercontent.com/25581533/142761233-6ce48d5e-01b1-42f3-9e7b-a57162dd00a0.gif)
Palemoon
![img](https://user-images.githubusercontent.com/25581533/142761248-a7167271-ae20-4073-96d3-c9790e709e3d.gif)
Basilisk

The title bar is designed to take advantage of OS-specific features such as highlight color in Windows and transparent background in Mac.

![img](https://user-images.githubusercontent.com/25581533/142760303-38a2d2d1-9c02-4f40-973f-c6941ac362b5.gif)
Highlight color of window title bar
![image](https://user-images.githubusercontent.com/25581533/142760276-106c7b79-dd6f-44e8-a992-d38c4356a26e.png)
Mac Vibrancy Effect

In addition, it supports various screen sizes and input devices thanks to the density setting and the drag space setting.

![image](https://user-images.githubusercontent.com/25581533/142760444-32ef305c-ce56-49b3-ad92-f74802872e2d.png)
Density setting
![img](https://user-images.githubusercontent.com/25581533/142760512-450b82b2-aa7f-47d0-a458-1cdfa35f8569.gif)
Drag space setting

Photon also actively tried performance improvements as part of Firefox Quantum.

At that time, XUL had a lot of problems([1](https://mozilla.github.io/firefox-browser-architecture/text/0003-problems-with-xul.html), [2](https://blog.mozilla.org/addons/2015/08/21/the-future-of-developing-firefox-add-ons/), [3](https://yoric.github.io/post/why-did-mozilla-remove-xul-addons/)), so XPCOM/XUL-based extensions were removed, and Chromium's Web extension was moved to, and the UI began to be [replaced with Web component-based](https://mozilla.github.io/firefox-browser-architecture/text/0004-xbl-web-components.html).

### Related Fork

Waterfox G3 is a photon based fork with Australis tab shape.
![image](https://user-images.githubusercontent.com/25581533/142760671-4464ad5b-4204-4d83-b200-71b9c4d221f3.png)


## Proton (v89, 2021.06)

This is the moment I started working on themes.

![image](https://user-images.githubusercontent.com/25581533/142763602-d81ba3db-d92b-4557-94d2-c8b2d4f085e5.png)

### Features

- Neatly organized menu
- Iscon that are pretty enough to remind of the edge
- Some of animations that I like & skeleton screens
- Stylish color scheme
- Moderate rounding
- Meticulous implementation

### Limits

- Excessively wide padding
- Remove icons from menu
- Feels like a button rather than a tab with a connected look
- Confusion of tab indicators
- Remove page action menu in address bar
- Delete bookmarks / library animations and illustrations
- The icon size of the new tab contents
- Changed the search bar of the new tab to be performed on the URL bar.

### Explanation

The disadvantages of proton design will be dealt with separately, so we will focus on the positive aspects.

What I like the most about Proton is that the menus and modal boxes are also styled and the messages are clearer.

![image](https://user-images.githubusercontent.com/25581533/142770968-183fae42-3b3e-46d0-b5a6-9aac27fcccc9.png)
Context menu
![image](https://user-images.githubusercontent.com/25581533/142770671-f47ee279-612b-4171-9561-510371bb16f7.png)
![image](https://user-images.githubusercontent.com/25581533/142770674-8eab4c92-4502-4107-b380-06e0b6c3088d.png)
Tooltip
![image](https://user-images.githubusercontent.com/25581533/142770881-8ef0b072-ae2a-496f-9dd7-2e6a16261f7a.png)
Dialog [Content design considerations for the new Firefox ](https://blog.mozilla.org/ux/2021/06/content-design-considerations-for-the-new-firefox/)
![image](https://user-images.githubusercontent.com/25581533/142770920-fc744d1f-26d3-4659-be91-70d7e8fed1f8.png)
Popup Box

Comparing colors and icons, more consistent color tones, thinner icons, and rounding stand out.

Different Kinds of Colors / Thick Icons / Right Angles in Photon

Proton's Consistent Colors/Thin Icons/Rounding

I also like the overall animation change, which is pretty neat.

![img](https://user-images.githubusercontent.com/25581533/142771051-b9cd2e05-4c94-48ea-95be-9c4f8a56f288.gif)
Reload animation
![img](https://user-images.githubusercontent.com/25581533/142771072-87c121d2-73ba-4adb-b5ea-d13dba8b1654.gif)
Download animation

Another important change is the introduction of a skeleton screen to make the start feel fast. (Only windows)

![image](https://user-images.githubusercontent.com/25581533/142771211-c439e74f-bd89-4d3a-931f-e637b2e6457c.png)
![image](https://user-images.githubusercontent.com/25581533/142771227-6f87e751-514b-4ce7-95c3-4f821172d286.png)
Loding progress [Performance in progress](https://blog.mozilla.org/performance/2021/08/05/performance-in-progress/)

![image](https://user-images.githubusercontent.com/25581533/142771312-aa11bfe2-5a13-40c4-a22a-eddf7eca011d.png)
Skeleton Screen

Other small but useful changes are when there is no favicon information, it is properly processed and displayed in a new tab.

![image](https://user-images.githubusercontent.com/25581533/142771284-42eb8a89-b857-4837-b851-9700f15acbdb.png)
![image](https://user-images.githubusercontent.com/25581533/142771299-820526dc-db0a-4044-96f3-f18067b3070f.png)
In Photon it was empty

![image](https://user-images.githubusercontent.com/25581533/142771609-559de849-e6aa-45da-8be4-87052f0382d4.png)
Automatically generated favicons (top row)

One of Proton's most puzzling decisions was the removal of the Page Actions menu button.
From heatmaps via telemetry

![image](https://user-images.githubusercontent.com/25581533/142771152-714b68da-f0c6-41f0-9839-956d22512df2.png)
Photon Hitmap [Modern, clean new Firefox clears the way to all you need online](https://blog.mozilla.org/en/mozilla/news/modern-clean-new-firefox-clears-the-way-to-all-you-need-online/)

The significance of the page action menu was to serve as a kind of overflow menu to cleanly drive infrequently used functions.
The low frequency of the heatmap was justified for its purpose and is not a reason to remove it.

Existing Australis also organized the menu based on the heat map, but it was limited to combining functions or changing the layout, and did not remove functions that were playing a sufficient role.

![image](https://user-images.githubusercontent.com/25581533/142771381-8cf3be6f-f49a-4d29-9d01-d194f8d75eb2.png)
Australis Heatmaps

Here, we only dealt with the UI of Firefox, but we are trying to achieve a competitive advantage by analyzing the strengths and weaknesses of at least 10 different browsers excluding Firefox and including them in the roadmap.
