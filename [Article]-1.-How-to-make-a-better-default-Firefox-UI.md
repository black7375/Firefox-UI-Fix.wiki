**Disclaimer: This article covers Firefox v89, and there are some improvements today.**

After the [release of Firefox v89](https://www.mozilla.org/en-US/firefox/89.0/releasenotes/) in 2021, there was a tremendous amount of controversy([reddit](https://www.reddit.com/r/firefox/comments/npdb3p/firefox_890_release_proton_ui_lets_help_each/), [HN](https://news.ycombinator.com/item?id=27353684)) over the UI, and this repository quickly gained popularity for addressing most of the issues.  
[Waterfox](https://www.waterfox.net/) and [Floorp](https://floorp.app/) browsers also set my theme as the default.

Between writing [that last post](https://github.com/black7375/Firefox-UI-Fix/wiki/%5BArticle%5D-0.-Firefox-UI-UX-history) and hesitating to write it, time has passed, it's 2023, and Mozilla has decided to [end support for Windows 7 and Windows 8](https://blog.mozilla.org/futurereleases/2023/07/06/firefox-support-for-windows-7-8-and-8-1/).
[Firefox v115](https://www.mozilla.org/en-US/firefox/115.0/system-requirements/) is the last version to support legacy Windows and will be available [until September 2024](https://support.mozilla.org/en-US/kb/firefox-users-windows-7-8-and-81-moving-extended-support#firefox:linux:fx122).

Of course, mozilla has cleaned up a lot of legacy code, and this project also required me to do a lot of work and remove features related legacy Windows.
So it seems like a good time to write this post.

Since this article also covers UI on legacy windows, I don't think it should put it off any longer than that.

What was better than the Proton UI in version 89?  
Let's dive right in.

## Principles

For me, there are 3 big and 16 small criteria for UI/UX design.  
I don't have the data or the environment to do A/B testing, so I have no choice but to predict user behavior, which is very important.  
I had to think deductively, using various theories.

- Intuitiveness: Be easy to understand and use.
  - Simplicity: Remove unnecessary things or make it simple to reduce cognitive burdens.
  - Visibility: Key features are visible for ease of operation.
  - Accustomably: Reduce the amount of learning to adapt quickly.
  - Consistency: Reduce the exception for easier remembrance.
  - Predictability: Reducing anxiety by making you think it's controllable.
  - Affordance: Provides clues how to manipulate.
- Efficiency: The goal should be achieved quickly and accurately.
  - Clearly: The distinction shuold be well-recognized.
  - Proximal: Close enough to move quickly.
  - Bulky: Large size is easy to recognize or move.
  - Snappy: Smooth and no janky for responsive
- Flexibility: Accepting requirements and minimizing mistakes
  - Accessibility: Accommodate a wide range regardless of age, disability, etc.
  - Functional: Accommodate a wide range of features to meet needs.
  - Contextual: Exist naturally in each situation.
  - Harmonious: Exist naturally in each elements.
  - Pleasure: Pursue satisfaction for fun or creatively.
  - Compatibility: consider lower version APIs, higher version roadmaps, upstream or OS, RTL, etc.

## Problems

I'd write down what the problem was that made me start this project and made people uncomfortable.

| Firefox v88 Photon UI                                                                                                          | Firefox v89 Proton UI                                                                                                          |
|--------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| ![Firefox 88 Photon UI](https://user-images.githubusercontent.com/25581533/292625424-3270270a-b550-4fd2-94a6-393e9babf03f.png) | ![Firefox 89 Proton UI](https://user-images.githubusercontent.com/25581533/292625428-bf8c59d4-5aa1-4123-aa30-699a2df383c7.png) |

When I tried the developer edition of version 89, I was in for a big shock.  
This is because, despite the neat first impression, it was just too uncomfortable.

There were three main issues.
- Tab: Tabs that look like buttons
- Padding: It's too big
- Icons: It's hard to read on its own

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292625802-1cf6ef43-31c6-4121-a8b3-2339e6e5a078.png" alt="Tab and Padding" />
  <img src="https://user-images.githubusercontent.com/25581533/292625804-3b8115d6-0d44-4af8-915e-0556efd0dfb5.png" alt="Padding and Icons" />
</p>

### Why Tab(Accustomably, Affordance)

#### Accustomably

Often referred to as [Jakob’s Law](https://lawsofux.com/jakobs-law/), when they encounter a new app, they expect it to behave the same way as the traditional UX they already know.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292626388-082e321b-1f5c-41f9-9f05-cecbeaa45beb.png" alt="Other Browsers Tab" />
</p>

Certainly, Firefox's new tab UI seems like a difficult adjustment.  
But saying that you shouldn't change your UI simply because you're not used to it can stifle progress and lead to decisions that only follow trends.  
You can be a fast follower, but you have to be careful because it stifles innovation.

#### Affordance

Okay, so it makes sense to provide another rationale.

I can use [Gestalt psychology](https://en.wikipedia.org/wiki/Gestalt_psychology) to describe the problem.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292629380-349d4c1e-b2e4-4219-b626-ab32e9cc367e.png" alt="Proton UI Tabs" />
</p>

- [Law of Proximity](https://lawsofux.com/law-of-proximity/): Off the toolbar, so feel it's a different group

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292629206-54dcd7fe-6bef-400a-9179-231a7fa31e1a.png" alt="Law of Proximity" />
</p>

- [Law of Similarity](https://lawsofux.com/law-of-similarity/): Different color from the toolbar, so feel it's a different group

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292629255-dd6d72c4-bc3b-45a9-bb62-312d201f2312.png" alt="Law of Similarity" />
</p>

#### Case Studies: Apple Safari

Apple has announced at WWDC that macOS 12 Monterey is getting an all new Safari browser.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292630910-6ec6dd07-857c-451c-8a55-b7dea8508e64.png" alt="New Safari UI" />
</p>

However, after many complaints from users, Apple came up with a compromise in Beta3 tabs that look like buttons.
- [macOS Monterey Beta 3: Apple Redesigns Safari Tab Interface Following Complaints](https://www.macrumors.com/2021/07/14/macos-monterey-safari-redesign/)
- [macOS Monterey beta 3 brings redesigned Safari tab interface to address complaints](https://9to5mac.com/2021/07/14/macos-monterey-beta-3-brings-redesigned-safari-tab-interface-to-address-complaints/)

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292630780-a7a9bcb7-6e8d-4b1f-bd81-3c6d3c3e9d4a.png" alt="Beta2 to Beta3" />
</p>

But it still failed, and Apple eventually declared a complete rollback to classic tabs.
- [Apple Releases Safari 15.1 for macOS Big Sur and macOS Catalina](https://www.macrumors.com/2021/10/27/apple-releases-safari-15-1-macos-big-sur-catalina/)
- [Apple reverts to more traditional Safari tab design in macOS Monterey RC following controversy](https://9to5mac.com/2021/10/18/apple-reverts-to-more-traditional-safari-tab-design-in-macos-monterey-rc-following-controversy/)

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292630830-88d954b3-c94c-4944-aa3a-d809954b8596.png" alt="Rollback safari UI" />
</p>

Apple isn't necessarily right, but the **"button-like tab"** can be criticized, given that it's not easy to roll back to the beginning many times.

### Why is too much space bad? (Visibility, Proximal, Bulky, Contextual)

#### Visibility

The first is intuitively understandable.  
The web browser is a web content viewer and should not interfere with showing content.

But Proton UI is losing out due to a lot of padding.  
This is fatal on devices with small screens, such as 13-inch laptops.
|                                                                                                                  |                                                                                                                  |
|------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| ![photon](https://user-images.githubusercontent.com/25581533/292632155-23cff8d2-bdeb-445f-b305-dfa9e85033c2.png) | ![proton](https://user-images.githubusercontent.com/25581533/292632134-3029c704-09d6-4e18-adbe-c35f28ba9805.png) |

#### Proximal & Bulky

There is a logical way to explain this.  
It's [Fitts's Law](https://lawsofux.com/fittss-law/).

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292635837-304b7e23-0fb1-4774-b88f-c850db8e0a13.png" alt="Fitts’s Law" />
</p>

The [Fitts's Law](https://en.wikipedia.org/wiki/Fitts%27s_law) predicts that the time required to rapidly move to a target area is a function of the ratio between the distance to the target and the width of the target.  
The formula and explanation for Fitts's Law is as follows:

$$\begin{eqnarray} 
MT &=& a + b \cdot ID   \\
&=& a + b \cdot \log_{2}(\frac{2D}{W})
\end{eqnarray}$$

- $MT$(Movement Time): Average time to complete the movement
- $a$, $b$: Constants that depend on the choice of input device
- $ID$: Index of difficulty
- $D$: Distance from the starting point to the center of the target
- $W$: Width of the target measured along the axis of motion

$a$ and $b$ are constants, so they don't matter.  
In other words, $ID$ is what matters, and the $\log_{2}$ can be omitted, as can the constants.

The ratio of $\frac{2D}{W}$ that is left over is important here.
1. $2:1$, so reducing the distance is the first step
2. Maximize the width, but not the distance
3. Fill in the extra space, to prevent padding from getting too large

Now let's compare which UI is easier to click.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292637069-0368aba6-6836-4a7b-86a3-2b15ebc70b05.png" alt="Proton padding" />
  <img src="https://user-images.githubusercontent.com/25581533/292637072-c089afcd-26d7-406b-bbe3-df586e614bd4.png" alt="Photon padding" />
</p>

As you might expect, `Photon(v88)` is easier to press.
1. The $W$ in the `Amazon` icon is larger
2. The $W$ in the menu is a little smaller, but the $D$ is much smaller.

Especially for the `Amazon` icon, the loss makes the clickable area look smaller than it actually is.  
It's a good idea to fill in the padding area to make the icon look bigger.

#### Contextual

In this situation, Mozilla [deprecated the compact UI](https://support.mozilla.org/en-US/kb/compact-mode-workaround-firefox).

But there was something even worse..  
Try to spot the difference in the following screenshot.

|                                                                                                                      |                                                                                                                     |                                                                                                                    |
|----------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| ![Compact UI](https://user-images.githubusercontent.com/25581533/292637885-28c17f05-b16b-4253-8bbb-702f1c565a96.png) | ![Normal UI](https://user-images.githubusercontent.com/25581533/292637896-2780e5d1-84ca-48f2-bce9-1c4ae73bcda6.png) | ![Touch UI](https://user-images.githubusercontent.com/25581533/292637908-3190a8d1-ad49-46e4-beb2-41cdaa506f85.png) |

That's a little hard, isn't it?
The answer is that the tab bar and toolbar are slightly different heights.

In v89, these were `Compact UI`, `Normal UI`, and `Touch UI`, respectively. Indeed!!!  
The difference between each UI was almost meaningless.

#### Case Studies: Google Chrome

It's also interesting to compare this to the UI spacing in the most popular browser, Chrome.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292639035-091a6864-9df2-4f51-827f-6f2653d51a4b.png" alt="Chrome UI" />
</p>

### Do icons help? (Clearly, Accessibility)

#### Clearly & Accessibility
[Content design considerations for the new Firefox](https://blog.mozilla.org/ux/2021/06/content-design-considerations-for-the-new-firefox/) and wondered if it would be a good idea to remove the icon.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292639502-e8c46d7e-25f5-4a1e-9778-e64fc62689fb.png" alt="Remove icons" />
</p>

I did a quick search and was able to find [Nielsen Norman Group's study of icons](https://www.nngroup.com/articles/visual-indicators-differentiators/).

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292639579-55dff9ce-1431-4e22-8504-7e85ab9f30db.png" alt="Compare four caces" />
</p>

The results of the study confirmed my suspicions.  
Text-only was the worst result.

|                                                                                                                             |                                                                                                                                             |                                                                                                                                                          |
|:---------------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------:|
| ![Average Task Time](https://user-images.githubusercontent.com/25581533/292640227-eb05e36f-abab-40ea-a708-f246052956ef.png) | ![Average Time to 1st Correct Click](https://user-images.githubusercontent.com/25581533/292640236-41c2d322-521d-4b0e-9b15-1a6fbd98b1ae.png) | ![Average Percentage of Correctly Selected Items](https://user-images.githubusercontent.com/25581533/292640245-d370267b-b678-4b3f-89ac-6bcab256db14.png) |
| Lower bars are better                                                                                                       | Lower bars are better                                                                                                                       | Higher bars are better                                                                                                                                   |

#### Case Studies: 2023 Chrome Design Refresh

[Chrome's new UI, rolled out this year](https://blog.google/products/chrome/google-chrome-new-features-redesign-2023/)[[reddit thread](https://www.reddit.com/r/chrome/comments/18is2yy/new_ui_megathread/)], includes icons.  
Although I don't like the shape of the icon.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292640643-6b9fad48-614f-491d-9d32-b153dd308810.png" alt="2022 Chrome" />
  <img src="https://user-images.githubusercontent.com/25581533/292640828-1f465a57-cd53-4ce5-aca6-c4ccdef494b5.png" alt="2023 Chrome" />
</p>

## Redesign Tabs

There's more to creating tabs than just how they look.  
Here we'll take a look at some of the `Lepton Theme` tab design choices.

### Tab states
- Simplicity, Consistency, Predictability, Affordance, Clearly, Functional, Harmonious, Compatibility

What is the states of the tabs you know?
1. Selected
2. Multiple Selected
3. Hover (Mouse up)
4. Text overflow
5. Tab overflow (Tab scroll mode)
6. Reaching tab resizing
7. Sound & Muted
8. Autoplay Block
9. PIP(Picture In Pictuure)
10. Pinned
11. Container
12. No favicon
13. Changed title
14. Loading
15. Unloaded
16. Crashed
17. Shared
18. Theme
19. UI Density
20. ...ETC

All of this needs to be **presented consistently** within `36px` to `240px`.  
This seems like a complicated problem.

Let's take a look at some common mistakes in the Proton UI.  

Which tab is the selected tab?
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292642217-8092d3f4-d33b-47b5-b1e6-f71a87bce387.png" alt="What is selecte?" />
</p>

The correct answer is to the left.  
The first(`Photon`) and third(`Lepton`) are easy to recognize because they are connected to the toolbar.    
To reduce visual overload, Lepton shortens the container indicator's in the background tab to make them shorter.

But secondly(`Proton`), it's hard to tell which tab is selected between the highlighted background color and the bar at the top.  
The top bar is the container tab indicator, which feels similar to the selected tabs in predecessor UI, `Photon`.

But what about when it's `Selected`, `Multiple selected`, `Hovered`, or `General`?
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292642607-70c1600f-172f-40b3-b3d7-e2237a0e7c60.png" alt="Other selected states" />
</p>

1. `Photon`:
   - Connected with a toolbar to recognize `Selected`
   - Easily distinguish between `Multiple selected` and `Hovered` with the color of the top context line
   - `Multiple selected`'s background color is distinct from `Selected`, and `Hovered`'s background color is closer to `General`.
2. `Proton`:
   - `Selected` and `Multiple selected` look almost exactly the same
3. `Lepton`:
   - Connected with a toolbar to recognize `Selected`
   - They all have different background colors to distinguish them


By comparing the results of setting many states arbitrarily, you can see how simple, consistent, and affordance `Lepton` is.
| Muted                                                                                                           | Muted + Hover                                                                                                           | Muted + PIP                                                                                                           | Muted + Hover + PIP                                                                                                           |
|-----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| ![Muted](https://user-images.githubusercontent.com/25581533/292643250-5c960381-7461-4548-80c3-af4ac61c9080.png) | ![Muted + Hover](https://user-images.githubusercontent.com/25581533/292643275-48ba7797-a2d9-4ebe-bd68-ac190fe4a247.png) | ![Muted + PIP](https://user-images.githubusercontent.com/25581533/292643288-d4a028e6-99f4-4918-b311-db7e2c6dd559.png) | ![Muted + Hover + PIP](https://user-images.githubusercontent.com/25581533/292643299-0d88c9b9-def6-4748-8d50-97b44f368193.png) |
1. `Photon`:
   - `Muted` is indistinguishable from `Muted + Hover`.
   - When the PIP indicator is present, `Muted`'s position changes significantly.
2. `Proton English`:
   - `Muted`, display only as text
   - `PIP` is only known when you are in `hover`.
3. `Proton Korean`:
   - Surprisingly, different display languages result in different UIs
   - `Muted` to hide the favicon
   - No indication is obtained when `PIP`
4. `Lepton`:
   - All the information is known, and the positions of `Muted` and `PIP` are constant
   - When `hover`, it gives a clear signal that it is controllable

Let's look at more cases.  
`Proton` was nearly impossible to use in Korean.
| Muted + Loading                                                                                                           | Muted + No favicon + PIP                                                                                                           | Muted + Pinned                                                                                                           | Muted + Pinned + Hover + Titlechanged                                                                                                           |
|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| ![Muted + Loading](https://user-images.githubusercontent.com/25581533/292644234-4dc224d0-aa6e-486c-ace6-722ecd047669.png) | ![Muted + No favicon + PIP](https://user-images.githubusercontent.com/25581533/292644168-e3128484-72d9-482b-9ce2-586a4a32c7ac.png) | ![Muted + Pinned](https://user-images.githubusercontent.com/25581533/292644158-055a7918-d9d8-4d52-8f6e-efd05839de62.png) | ![Muted + Pinned + Hover + Titlechanged](https://user-images.githubusercontent.com/25581533/292644219-38a3b772-45ac-4aa1-911a-2978f57d3cde.png) |
1. `Photon`:
   - Useless icon when `Muted + No favicon + PIP`
   - `Muted + Pinned + Hover` has a different effect than `Muted + Hover`
   - There is a lot of information overload in `Muted + Pinned + Hover + Titlechanged`
2. `Proton English`:
   - Useless icon when `Muted + No favicon + PIP`
   - `Muted + Pinned + Hover` is indistinguishable.
3. `Proton Korean`:
   - `Loading` indicator to hide the `Muted` icon
   - No indication is obtained when `PIP`
4. `Lepton`:
   - Always represent all information
   - If `No favicon`, replace it by increasing the size of `Muted`.
   - The position is always the same, even when `Pinned`
   - If the locations overlap, like `Container` and `Titlechanged`, combine them to display.

### Utilizing space

`Lepton` also has a smart and efficient behavior based on the width of the tab.
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292645331-5ffe61ce-e8c5-49e5-abc8-46ad90387a07.png" alt="Full width" />
  <img src="https://user-images.githubusercontent.com/25581533/292645354-61e95b09-20eb-49a7-ad38-3422ac46dea1.png" alt="Width reaches end" />
  <img src="https://user-images.githubusercontent.com/25581533/292645401-ce4804af-4368-4d20-8658-026513cc2849.png" alt="Width reaches end with hover" />
</p>

1. Like `Proton`, it shows all the close buttons when there is enough width.
2. If the tab reaches the end and runs out of width, similarly hide the close button on the background tab.  
   The size of the close button has been reduced to reduce accidental clicks.
3. You can still close it by hovering over the background tab.

Adjust the padding and gradient so that the tab titles are also effectively visible.
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292646141-c562986d-fcdc-4225-b8aa-7041354e99cf.png" alt="Effective width" />
  <img src="https://user-images.githubusercontent.com/25581533/292645086-d5ea7232-3069-4b10-96a9-f0826d45f36f.png" alt="Effective height" />
</p>

1. `Lepton` sees the `New` text on the last. By using an optical illusion to save space.
2. `Lepton` is a wiki with the words clearly visible. (Adjust only when width is insufficient)
3. `Lepton` shows more of web contents
4. `Photon` and `Lepton` have tab separators

### Distributions

There are certain criteria for what constitutes a good UI for each person, but it's also a matter of "taste" to some extent.

The following are all good examples:
1. Lepton with common tabs to match Proton
2. Photon tabs with context lines at right angles
3. Original proton tabs


So I've picked three cases to match the concept of distributions.
<p align="center">
  <img src="https://github.com/black7375/Firefox-UI-Fix/assets/25581533/6ba728f9-71ed-42f4-9c84-6eb03192d921" alt="Each tab design" />
  <p align="center">Lepton, Photon, Proton like tabs</p>
</p>

My theme in particular is known for its support for Photon tab UI.

## Add icons and adjust padding
### Panel and context menus
Icon and adjusting the padding eliminated the previous complaints.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292646313-15ddbbbb-27b7-44bb-acb3-3d6960db721b.png" alt="Panel and icons" />
  <img src="https://user-images.githubusercontent.com/25581533/292646315-070a0a01-5f39-4a25-8cf3-b4a23f2efe18.png" alt="Context menu and icons" />
</p>


There was an [issue with unbalanced strokes](https://github.com/black7375/Firefox-UI-Fix/issues/213), but our great contributor [@zapSNH](https://github.com/zapSNH) fixed it and now we have a top-notch set of icons that are consistent and recognizable across browsers.

| Edge                                                                                                                 | Chrome                                                                                                                 | Lepton                                                                                                                 |
|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| ![Edge panel](https://user-images.githubusercontent.com/25581533/292646506-62aa0e75-3648-49a4-81dd-b5ccf0e928af.png) | ![Chrome panel](https://user-images.githubusercontent.com/25581533/292647376-b58a3554-f09a-4261-8ade-dee2e2dfc417.png) | ![Lepton panel](https://user-images.githubusercontent.com/25581533/292646391-146bb80c-0920-421d-8577-90729fe3da14.png) |

1. Edge
   - Menu whose icons are blank for no particular reason
   - They are consistent, but they look too much the same throughout and are difficult to scan
   - The metaphor of some icons is confusing, like `New InPrivate window`. (It took me a long time to realize it was a person)
2. Chrome
   - The icon style is not modern
   - The icon style is angular compared to the rounded UI
   - The icon looks too small for the size of the text
   - The icon size is disproportionate
3. Lepton
   - The icon style is modern
   - There is a consistent set of appropriately sized icons
   - Filled icons increase the likelihood of scanning (Only for important icons)
   - Metaphors distinguish the appearance of icons

The same goes for context menus.
| Edge                                                                                                                    | Chrome                                                                                                                    | Lepton                                                                                                                    |
|-------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| ![Edge tab menu](https://user-images.githubusercontent.com/25581533/292647620-e0a95256-ec53-4c63-98dd-0173e0efafca.png) | ![Chrome tab menu](https://user-images.githubusercontent.com/25581533/292647632-4a36345d-9d36-403f-8e05-8323e1a427de.png) | ![Lepton tab menu](https://user-images.githubusercontent.com/25581533/292646455-6512b725-e0f9-4842-aee0-b3ae12ef3a39.png) |

- Edge: I don't know why there is no icon for `Add all tabs to favorites`.
- Chrome: The icon doesn't exist at all.
- Lepton: The icons are laid out in a way that makes them clearly distinguishable.

In the context menu for web pages, only Firefox has a group of shortcuts at the top.  
It achieves some quickly accessible effects like the [pie menu](https://en.wikipedia.org/wiki/Pie_menu).

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292646475-146c82ba-9164-4c18-9c97-0d43197d9774.png" alt="Shorcut group" />
  <img src="https://user-images.githubusercontent.com/25581533/292648141-8c33cc28-2828-4b36-a6fe-3120b88c661c.png" alt="Pie menu" />
  <p align="center">Shortcut group vs Pie menu</p>
</p>

### More cases

The following image is a set of icons before they were updated, so the quality is poor, but it should serve as an example.  
The global menu and various panels have icons, and you can see them change as folders are opened.
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292648475-3725677c-1963-456d-b3e4-758badc6e7f9.png" alt="More padding samples" />
  <img src="https://user-images.githubusercontent.com/25581533/292647954-e538d6c9-6d69-499c-bab1-c1133e639f27.png" alt="Global and library menu" />
  <img src="https://user-images.githubusercontent.com/25581533/118403040-1cb80300-b65c-11eb-9c01-cbc1a3955922.png" alt="Another panel icons" />
</p>

1. Menus and panels will definitely shrink in size.  
   The start of the text is aligned.
2. The global menu also have icons.
3. Add icons to the menu of each bookmark library folder and responds when it is opened.
4. Add icons for different case layouts.

## Theme

### System default theme
Lepton provides a UI that adapts to different OS and their settings.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292660579-0c83b0b3-1786-4fbf-b85b-93a629ca50d8.png" alt="Each os" />
</p>

1. Windows 7: Follow the aero window design closely
2. Windows 8.1: Just like Windows7, I've made sure that the title board blends in nicely.
3. Windows 10 Light: I followed Windows 10's `Legacy Edge` colors to make it look the best for Windows 10.
4. Windows 10 Dark: Same as above
5. Windows 10 Dark + Accent titlebar: Windows 10 has a titlebar accent color setting. If it is enabled, you should follow it.
6. MacOS Light: On a Mac, it should follow the color of the Mac.
7. MacOS Dark: Same as above

If you're using Windows 11, you can use the `userChrome.compatibility.os.win11` option to use Windows 11 colors similar to Edge.

It works well on Linux, of course, and fixes color issues and non-native titlebar button issues.
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/199344761-85cf6b04-cbd6-4205-9dcc-d9b0e8f262de.png" alt="Linux System Theme" />
  <img src="https://user-images.githubusercontent.com/25581533/199344567-c3992176-46b8-4c9b-95b8-5f462ce2ecae.png" alt="Linux System Theme with AccenctColor" />
  <p align="center">Linux color issue</p>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/163780045-af7d8713-f69b-41ba-803a-a0ab0f0796d9.png" alt="Linux none native titlebar button" />
  <img src="https://user-images.githubusercontent.com/25581533/163780233-bd7891e7-facd-40da-8392-c0d6611ef3a9.png" alt="Linux native titlebar button" />
  <p align="center">Linux titlebar button</p>
</p>

Speaking of which, there are times when you need to make space for a titlebar button in the toolbar, like in [Tabs on bottom](https://github.com/black7375/Firefox-UI-Fix/wiki/Options#tabs-on-bottom) or [One Liner](https://github.com/black7375/Firefox-UI-Fix/wiki/Options#one-liner).

Each OS has different values and locations.
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292660747-f6621beb-f07d-4774-980c-7ab2a4e763de.png" alt="Title button size" />
  <img src="https://user-images.githubusercontent.com/25581533/292668897-86d197bc-7465-4aa2-8a45-65f03e6e0a50.png" alt="gnome tweak tool" />
</p>

1. Win7,8: 105px, right
2. Win10: 138px, right
3. Mac: 72px, left
   - Fullscreen uses native UI and should be treated as 0px
4. Linux: 84px (May vary by system theme)
   - Can be positioned on both left and right
   - May or may not have three buttons

### Improvement proton theme

I've shored up the shortcomings of the Proton theme and filled in the details.

Fixed accessibility issues caused by the lack of color contrast in the Proton theme itself.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/199343515-c2d8ac21-2244-45b4-b5da-2b7c817abfe7.png" alt="Bundle Light Theme" />
  <img src="https://user-images.githubusercontent.com/25581533/199343306-81d4ebd0-2f09-48d0-81b6-bec50909cd4b.png" alt="Bundle Light Theme Contrast" />
  <img src="https://user-images.githubusercontent.com/25581533/200206479-c1f094c5-0074-46db-95be-a416e454e243.png" alt="Bundle Dark Theme" />
  <img src="https://user-images.githubusercontent.com/25581533/199343694-ad87dd1a-b274-40b2-af55-692382e58ab3.png" alt="Bundle Dark Theme Contrast" />
  <p align="center">Improved color contrast and outline shadow for bundled themes</p>
</p>

I've applied the proton theme to the parts that don't have it.  
It was a process of creating more uniformity.

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292678164-52618dcf-0302-42b2-9355-3c63853c2c65.png" alt="Page infos" />

|                                                                                                                                           |                                                                                                                                         |
|-------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| <img src="https://user-images.githubusercontent.com/25581533/200057882-0f99e63f-3dfb-48ba-b334-028927887f30.png" alt="Pure dialog" />     | <img src="https://user-images.githubusercontent.com/25581533/200057749-939ad8e6-3b50-4f1a-877f-941400ee387e.png" alt="Proton dialog" /> |
| <img src="https://user-images.githubusercontent.com/25581533/200389674-808f2450-20ea-400f-b703-49a743f0896c.png" alt="Non proton page" /> | <img src="https://user-images.githubusercontent.com/25581533/200389580-f1269d83-d933-49a5-9952-bfbf5dd3e380.png" alt="Proton page" />   |


  <p align="center">Proton theme apply</p>
</p>

I also applied dark mode to the parts that weren't applied.

<p align="center">

|                                                                                                                                          |                                                                                                                                         |
|------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| ![Light notification at darkmode](https://user-images.githubusercontent.com/25581533/200136566-3e75a44a-419f-4cf2-8bc4-9badcc9b3b68.png) | ![Dark notification at darkmode](https://user-images.githubusercontent.com/25581533/200136595-2992e719-2a8f-4fe3-899d-f6e03541bbb2.png) |
| ![Addon Site Light mode](https://user-images.githubusercontent.com/25581533/200388437-3c72c124-e80c-4cd1-89b8-abb60434c093.png)          | ![Addon Site  Darkmode](https://user-images.githubusercontent.com/25581533/200386932-dcb54ef2-3321-4352-a6e3-3e093585a659.png)          |
| ![Support site Light mode](https://user-images.githubusercontent.com/25581533/200388698-ccb46344-7d19-461b-90fb-34abf2660530.png)        | ![Support site Dark mode](https://user-images.githubusercontent.com/25581533/200387267-b3ea7d12-c37c-4148-bf9d-430cee94e998.png)        |


  <p align="center">More darkmode</p>
</p>

Finally, I've made sure that the colors apply well if you're using a custom theme rather than the default theme.  
It would be great if you could infuse enough of your personality into the products you use.

<p align="center">

|                                                                                                                               |                                                                                                                                                |
|:-----------------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------:|
| ![Context Menu](https://user-images.githubusercontent.com/25581533/200136538-1ecc24a2-a38d-4212-9fc6-fff835d7dbf9.png)        | ![Context Menu with Fully color](https://user-images.githubusercontent.com/25581533/200136539-75cdb908-d410-4ef7-8cc5-85849898b47b.png)        |
| ![Infobar](https://user-images.githubusercontent.com/25581533/200061764-345a1044-d9c7-4d43-9c78-91f70b62c4b2.png)             | ![Infobar with Fully color](https://user-images.githubusercontent.com/25581533/200061731-cc6673da-e270-45e3-9de9-15b6cc33aaf6.png)             |
| ![Sidebar](https://user-images.githubusercontent.com/25581533/200060668-491e4e60-e33e-4c7d-a1cd-ce0b1a2f5d7e.png)             | ![Sidebar with Fully color](https://user-images.githubusercontent.com/25581533/200060553-f277f5a5-7f19-4aa7-82b5-0d4bec6478df.png)             |
| ![Bookmark Popup](https://user-images.githubusercontent.com/25581533/200060957-b72d9306-e260-49bf-a475-5da854c56c84.png)      | ![Bookmark Popup with Fully color](https://user-images.githubusercontent.com/25581533/200060440-0b9eef88-b72e-44d0-b44f-cff7b18ec8d6.png)      |
| ![Popup Auto Complete](https://user-images.githubusercontent.com/25581533/200063187-38d3a297-d09c-4284-afd3-fac9f30ff37a.png) | ![Popup Auto Complete with Fully color](https://user-images.githubusercontent.com/25581533/200063441-d93c8f07-1d95-481d-8d06-96474d4f207c.png) |


  <p align="center">Colorful components</p>
</p>

In tables and lists, I've added a different color for even rows to make them easier to read.
<p align="center">

|                                                                                            |                                                                                           |
|:-------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------:|
| ![Even table](https://github.com/black7375/Firefox-UI-Fix/assets/25581533/43b8aaed-b57e-473b-a431-780da362b398) | ![Even list](https://github.com/black7375/Firefox-UI-Fix/assets/25581533/cf61eeee-5c24-4256-8537-2aec01423298) |


  <p align="center">Even row background color for table and list</p>
</p>

Finally, audio player has curved borders to follow the Proton design, and the video player has made the content more visible.  
I've also modified the icon to make it look better.
<p align="center">

  ![Audio Player](https://github.com/black7375/Firefox-UI-Fix/assets/25581533/889ed7a9-0cd9-4bdf-ae68-adce128fb3e9)
  ![Video Player](https://github.com/black7375/Firefox-UI-Fix/assets/25581533/fc6867c5-aa1e-43a7-ac71-41a187e202ba)

  <p align="center">Media player(Audio, Video)</p>
</p>

### Interactions

There are interactions to help you understand what's going on, as well as interactions to entertain users.

#### Helpful interactions
Changes in mouse pointer when hovered over, or changes in the elements, provide appropriate hints that something is being done.

|                                                                                                                                    |                                                                                                                                   |
|:----------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------:|
| ![General cursor](https://user-images.githubusercontent.com/25581533/200074638-c8d4aee9-8c3d-4e98-a9f0-8d14cb38855f.png)           | ![Pointer cursor](https://user-images.githubusercontent.com/25581533/200074623-be3296a2-6758-48e2-ae05-b5c5466f8646.png)          |
| ![No field border at hover](https://user-images.githubusercontent.com/25581533/200075729-dbc56bbd-cb2b-44bc-a657-157c83d700df.png) | ![Field border at hover](https://user-images.githubusercontent.com/25581533/200075971-7658dbaa-7017-49ca-9d48-49a180b266db.png)   |
| ![Download panel](https://user-images.githubusercontent.com/25581533/200077701-a072ea9b-bf7b-4cdb-b984-e940a17c12a6.png)           | ![Improved download panel](https://user-images.githubusercontent.com/25581533/200077632-c7de6dee-e065-4558-a354-e28f1c2235b8.png) |

1. If the action is different in nature and appears smaller than other actions, such as a zoom command in a panel, it helps to change the mouse pointer.
2. It's intuitive when the mouse is over a field and it has a border to indicate that it can be pressed.
3. The text of active items has accent color.  
   Make the deleted items grayscale icons as if they were disabled, and stroke the titles. However, if you hover, you will see the title without strokes.

#### Animations

Animations make the UI feel smoother and more natural.  
But sometimes it also makes the behavior feel **"slow"**.

Therefore, I designed it like this:
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/292717919-e3b126df-74fc-4d75-a96e-8f9c534fb101.png" alt="photon animation easing" />
  <p align="center">Easing curve of photon</p>
</p>

1. Follow the [easing curve of photon](https://firefoxux.github.io/photon/motion/duration-and-easing.html), accelerating rapidly at the beginning and decelerating smoothly at the end
2. Follow the above principle and shorten the duration of the starting animation to make it feel like it's reacting **"fast"**.
3. Follow the above principle and lengthen the duration of the exit animation to make it feel like a **"soft"**.
4. Larger objects have a longer duration than small
5. The duration inside the nested object should also be long

The limitations of the GIF format make it look choppy, but it's actually smoother

<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/200085379-306313dd-d84f-460e-b57b-1be6905e714e.gif" alt="Smooth background color animation" />
  <p align="center">Background Color</p>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/200085383-2e660ddb-0ee3-4c99-a973-a7ab5a54686c.gif" alt="Arrow rocate animatin at bookmark popup" />
  <p align="center">Arrow rocate</p>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/200085371-3f657c4e-35a9-49a3-868b-0884a39a4767.gif" alt="Container indicator animation" />
  <p align="center">Container Tab</p>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/200085391-ae578b6c-6587-4f27-b1ca-e4619d9444f5.gif" alt="Sound and pinned tab animation" />
  <p align="center">Sound & Pinned Tab</p>
</p>
<p align="center">

|                                                                                                                                     |                                                                                                                             |
|:-----------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------:|
| ![Sidebar Animation Removed](https://user-images.githubusercontent.com/25581533/185017935-cb20eed6-c255-4258-889d-9f92610e1433.gif) | ![Sidebar Animation](https://user-images.githubusercontent.com/25581533/185017937-c6597430-81ec-4cf1-abb3-c91c157b735c.gif) |

  <p align="center">Sidebar</p>
</p>

The same applies for optional features that are not default.


<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/185801569-02582a13-7753-4fe3-bc5a-e2418e61a14d.gif" alt="Autohide Back Button" />
  <p align="center">Autohide Back Buttonr</p>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/185802825-58b6e583-185a-4cdd-9afe-73a40fd14a53.gif" alt="Autohide Page Action" />
  <p align="center">Autohide Page Action</p>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/25581533/185805032-2daf2655-5236-43e2-8620-7fe52478b480.gif" alt="Autohide Tab Bar" />
  <p align="center">Autohide Tab Bar</p>
</p>

#### Illustrations

[Photon's friendly illustrations](https://firefoxux.github.io/photon/visuals/illustration.html) reduced the embarrassment of the error.  
So I restored it.

Of course, it's great for a welcome
<p align="center">

|                                                                                                                        |                                                                                                                                          |
|:----------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------:|
| ![Wellcom back](https://user-images.githubusercontent.com/25581533/200394264-88d4554e-d8fc-4aac-9b91-e73a1ed56e2b.png) | ![Wellcom back with Illustration](https://user-images.githubusercontent.com/25581533/200393644-edb4b282-842a-4061-9608-e7fb1e4baeeb.png) |

  <p align="center">Welcom back</p>
</p>
<p align="center">

|                                                                                                                     |                                                                                                                                       |
|:-------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------:|
| ![DNS error](https://user-images.githubusercontent.com/25581533/200394372-e0e53deb-4554-4706-962f-c3ca0bfed8cb.png) | ![DNS error with Illustration](https://user-images.githubusercontent.com/25581533/200393163-624fe73d-0aeb-44e0-a8fd-9a953fe89e49.png) |

  <p align="center">DNS error</p>
</p>
<p align="center">

|                                                                                                                           |                                                                                                                                             |
|:-------------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|
| ![Session restore](https://user-images.githubusercontent.com/25581533/200394547-8dd051e6-1c78-444c-8d9b-e960a9fb0131.png) | ![Session restore with Illustration](https://user-images.githubusercontent.com/25581533/200393388-2112cd9c-1d4c-40e4-b300-796db82213cf.png) |

  <p align="center">Session restore</p>
</p>
<p align="center">

|                                                                                                                         |                                                                                                                                           |
|:-----------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------:|
| ![Search result](https://user-images.githubusercontent.com/25581533/292733270-a1c6b9f9-60a9-4a15-9194-41885da4fd6c.png) | ![Search result with Illustration](https://user-images.githubusercontent.com/25581533/292730815-f80e9405-bc1b-494a-b7df-76d085c1c65a.png) |

  <p align="center">Search result</p>
</p>

## Conclusion

This theme takes into account customs, psychology, and research findings and inherits the best of the existing themes.  
It also supports OS, dark mode, custom themes and interactions to suit your situation.

Of course, there are some things we can't do due to the limitations of CSS, like [page action button behavior](https://github.com/black7375/Firefox-UI-Fix/wiki/%5BArticle%5D-0.-Firefox-UI-UX-history#explanation-4).

Now, you should have a better idea of the goal of my theme:  
**"🦊 I respect proton UI and aim to improve it."**

Discuss on [Hacker News](https://news.ycombinator.com/item?id=39428409).