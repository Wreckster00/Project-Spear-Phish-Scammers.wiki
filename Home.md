# Documentation of Project Spear Phish Scammers

## Introduction
Project Spear Phish Scammers is a web app designed to precisely pinpoint the GPS location and obtain other handy data of a targeted person. The target can be anyone whose live location or residential location data is vital, as their current whereabouts are unknown to you. The valuable data you obtain from the target is their live GPS coordinates and possibly their residential location if done with one particular tactic explained below. You also obtain the following with just a click on the link of your hosted web app: public IP address, timestamps in ISO 8601 format, and device’s operating system (browser user agent).
The purpose of this project is to fight back scams. For instance, a swindler who disappears after defrauding you.

**Disclaimer: This web app is merely a social engineering tool to ease the process of finding out a fraudster’s location and it does not substitute criminal investigation. If you are facing any serious consequence of a fraudulent act, you must report the incident to your local police department. Do not use this for illegal purposes.**
## Getting Started
To set up the web app on the internet you would need a web hosting service provider. You can buy a cheap hosting plan if your needs are small-scale. There are free hosting providers, for example, Hostinger’s 000webhost. Hosting providers can differ according to your location, do your research. A free hosting plan fulfils all the dependencies of this web app to work.
<br>A disadvantage of a free hosting plan is the URL for your hosted website; it will also have the name of your hosting provider then followed by your domain name and vice versa. If you suspect that the target is tech-savvy, the URL of a free hosting provider may look suspicious to him and may result in not clicking it. To overcome such possibilities, it is safe to buy a cheap hosting plan where the URL of your website will look legitimate to anyone.
Once you have your hosting account, you do not need to install a CMS (Content Management System) like WordPress, as this web app works perfectly without a CMS. Feel free to use CMS If you want to do advanced-level stuff.
<br>Go to the dashboard of your hosting account, then to the file manager and upload the files directly to a directory where index.html is supposed to be placed. Make sure the following files are uploaded: `index.html`, `index.css`, `style.css`, `page2.html`, `page2.css`, `vital.php`, `Basic-info.php`, `denied.php`, `package.json`, `404.html`, `404.css`, `public` (a folder where you should put the visuals that will be displayed on the website).
## Usage
### Tailoring the First Page
Keep the name of your website relevant to the subject content of your website. The landing page(`index.html`) should be descriptive of what your website is about and must contain previews of visuals such as images/videos/gifs that should be enticing for the visitor (target) and should make them want to watch more of it. You must tailor your website with text and visuals to such an extent that it should tend to induce a compulsive behaviour in your target, resulting in them clicking the button just below the preview, to watch more of such content. That button should lead the target to the second page of the website.

>[!TIP]
>For this tool to work best you must know who your target is. If your target is a single male or female, enticing him with legal pornographic content will be your shot and it can have a high success rate. Research studies suggest that 50% to 99% of men and 30% to 86% of women are addicted to porn and comprehend compulsive behaviour with porn usage.[1][2][3] <br>A knack to view porn with added compulsive behaviour makes an easy exploitation against human behaviour. Based on these two factors, the success rate against a male target will be higher compared to a female target. 
<br>By all means, feel free to use non-pornographic content against your target, and make sure it fits best for them.
### Workings of Second Page
This page plays a crucial role in obtaining the target’s precise location. The page contains a blurry box, and a button with a text block instructing the target to unlock the box. The box is unreadable, unselectable and uncopyable. Once the target clicks the button a location permission prompt occurs and when location access is granted, the box becomes accessible and links within it can be opened.
<br>Place links within the box by editing the `page2.html` file. Now the links within the box must be embodied as valuable to the target. If the context of your website is based on pornographic content, you can put forward a great pornographic collection of a particular model whose content is available for free on social media such as Reddit, X (formerly Twitter), etc. Or make a collection of an OnlyFans model, upload the collection to the cloud such as Mega, Google Drive, etc. Make sure the content that is uploaded to the cloud is premium or premium-like. And configure the link such that anyone on the internet can access it.
### Obtaining Live Location vs Residential Location
By default, the web app will redirect the visitors to the second page (`page2.html`). This behaviour of the web app will get you the live location, i.e. the target visits the site at his whim. During the process, the target could be outside having a coffee, walking in the neighbourhood, visiting his friend’s house, scamming others, etc. It diminishes the chance of the target being in his house. The live location could be not of great use to you if you especially want to grab/raid the swindler in his house.
<br>The best tactic to obtain the target’s residential location is allowing him to access the website only at night and early morning. Between 11 PM to 5 AM the majority of people, most probably reside at their home. The landing page has a button to navigate the visitor to the second page, now instead you can configure the web app to display a popup when the button is clicked outside the 11 PM - 5 AM timeframe, which acts as a barrier to not allowing them to access the second page during the daytime, since the target could be anywhere outside his house. I do not encourage you to add a barrier in their way. One good way to avoid the barrier and still obtain their residential location is to send them the link between 11 PM - 5 AM. More info on that is given below
### Getting the Target to Visit Your Website
_This whole section is an illustration of a website whose context is based on pornographic content. If you choose a non-pornographic context be sure to craft your pitch message in a similar fashion._

As mentioned earlier, the model you picked to make a pornographic collection of and upload it to the cloud. Make sure you grab the model’s Instagram profile link where she posts clean content and DM the link to the target. You should be able to message the target through WhatsApp, Email or any medium of social media. Be sure to mask your identity first before messaging the target.
<br>You should craft the pitch message in a way that the target must understand that you are a member/agent of a company that runs the premium model website. The target should also know the company randomly selects individuals for free access to the model’s premium content.
Here’s an example of how the pitch message should look like:

```
Dear John,
  I am an agent/member of Private Model, Ltd. business and we are keen to inform you that you are a lucky man who has got one week of access to <@modelname>'s premium xxx content. 
Be sure to eyeball her Instagram: <Insta_profile_link_here>

Here’s your lucky link: <believable_url_of _your_website.com>

How did you get lucky?
We conduct a lucky draw on thousands of individuals every week and reward them with access to a premium collection of models for one week.

Prerequisites
We only run our business in <your_country_name>, make sure you are in the country before you access the explicit content.
You may lose access if you migrate to another country.

Also, make sure to only visit the website between 11 PM - 5 AM IST. You cannot access the xxx content outside those hours.
P.S: If you want we will inform you @11PM when the website is open.  
(Only mention the above paragraph if you want the target's residential location, else remove it for live location.)
```
Although they won’t lose access even if they travel anywhere in the world, it may create a constraint on the target to stay in their house and prevent them from hanging out uselessly. Also, they would get the idea that location permission is important to access the premium content, this reduces the chance of denying location permission.
## Features
### Responsive Design
This web app’s design is responsive to almost every commonly used device. It is also responsive to smartphones with the lowest width of 320px and completely responsive to any pixel resolution above 320px including desktops.
### Second Page Features
A javascript function named `requestLocationPermission()` is called when the target clicks the `Allow` button. Here’s what the `requestLocationPermission()` do: 
- If the target successfully allows the location access when prompted, the blur effect from the box is removed, and links within the box are clickable and selectable.
- The target’s accurate GPS coordinates in “Latitude:” “Longitude:” format gets registered. 
- It also registers the User Agent of the browser which helps to find the operating system of the target's device. 
- It also registers a timestamp of when the `Allow` button was clicked, the timestamp is in ISO 8601 format: <br>`yyyy-MM-dd'T'HH:mm:ss.SSSXXX`. In the mentioned timestamp string, the time will be in UTC by default, you should use a time converter to convert the UTC to your local time.
- It also registers the public IP address of the target.
- All the above values are transferred to the vital.php file, this file organises the textual data and appends them to the file named `Target-Data.txt`. This text file is automatically generated when the target triggers the website and it is saved in the same directory where the index.html file is present. The `vital.php` file keeps appending the target’s data to the generated text file.
- As you obtain Latitude Longitude data in the `Target-Data.txt`. Paste it on the search bar of Google Maps. For example, the data is “Latitude: 22.443946 Longitude: -74.220322”. Paste the coordinates in the following format: 22.443946, -74.220322
- If the target denies location permission when prompted, the `denied.php` file is called, this file then appends the string “Location Permission was denied” to the `Target-Data.txt` file. The box has no effect and stays blurry and inaccessible by default.
### Landing Page Features
Any visitor on the landing page (i.e. home page or first page) will automatically register their public IP address, timestamp in ISO 8061 format and browser user agent of the target, without acknowledging the target/visitor. All the mentioned values are transferred to the `Basic-info.php` file, which organises textual data and appends to `Target-Data.txt`.

This feature of the landing page is designed in such a way that, when you have no luck with the target not visiting the second page or denying location access, the mentioned values can still be used to find out vague info about the target.
Here, the public IP can also be used to obtain the GPS coordinates of the target's ISP. These coordinates cannot be used to precisely measure the target’s current location. These coordinates are useful to find the target’s current city/town. You can use https://www.iplocation.net/ip-lookup to convert the IP address into location data.
<br>This page has a popup feature which does not allow the target to access the second page where the rewarding links are kept. When the `Watch More` button on the first page is clicked outside the 11 PM - 5 AM timeframe the popup is displayed. If the button is clicked between the 11 AM - 5 AM time frame there will be no popup, it will redirect the target to the second page. This popup feature is particularly useful if you want the target’s residential location as discussed above in the subsection “Obtaining Live Location vs Residential Location”.
## Configuration:
### Popup
If you opt to obtain the target's residential location you must first configure the popup to display. Now by default the web app will redirect you to the second page. To activate the popup feature make the following changes to the `index.html` file:

```html
<!--<script>
      function redirectToPage2() {  //directly sends the target to second page
          window.location.href = 'page2.html';
      }
    </script>-->
    <script>
      document.getElementById('redirector-btn').addEventListener('click', function() {
        var now = new Date();
        var hour = now.getUTCHours() + 5; // Convert to IST
        var minute = now.getUTCMinutes() + 30; // Convert to IST
        if (hour >= 23 || hour < 5) {
          window.location.href = 'page2.html';
        } else {
          document.getElementById('home-pop-up-id').style.display = 'flex';
        }
      });
    </script>
```

We have commented on the javascript function which directly sends the user to the second page.
Now you can configure the popup to display at your local time, the popup is set to IST (Indian Standard Time) by default.

```html
<script>
      document.getElementById('redirector-btn').addEventListener('click', function() {
        var now = new Date();
        var hour = now.getUTCHours() + 5; // Convert to IST
        var minute = now.getUTCMinutes() + 30; // Convert to IST
        if (hour >= 23 || hour < 5) {
          window.location.href = 'page2.html';
        } else {
          document.getElementById('home-pop-up-id').style.display = 'flex';
        }
      });
    </script>
```

Here’s how you can change the local time in the code:
For example, If your local time is EST (Eastern Standard Time) you must make changes to the hour and minute line in the following way:

```html
<script>
      document.getElementById('redirector-btn').addEventListener('click', function() {
        var now = new Date();
        var hour = now.getUTCHours() - 5; // Convert to EST
        var minute = now.getUTCMinutes(); // No adjustment needed for minutes
        if (hour >= 23 || hour < 5) {
          window.location.href = 'page2.html';
        } else {
          document.getElementById('home-pop-up-id').style.display = 'flex';
        }
      });
    </script>
```

The method to convert the code time to your local time is by referring to the UTC. IST is 5 hours 30 minutes ahead of UTC, so we did an addition of 5 hours and an addition of 30 minutes in the code. Similarly, EST is 5 hours behind the UTC so we only subtracted 5 hours and no adjustment was needed for minutes.
### Location Prompt
The default behaviour of the web app is that the target must click the `Allow` button then the browser location prompt is displayed to which the target grants the location permission. If you find this behaviour elusive, you can change it to automatically ask for the location prompt as the second page loads without the target explicitly clicking a button to grant location permission. Here’s how you can change the code in the `page2.html` file:

```html
<div class="page2-container3">
              <button
                type="button"
                id="button-animate"
                class="page2-button button"
                onclick="requestLocationPermission()"
              >
                <span class="page2-text06">
                  <span>Allow</span>
                  <br/>
                </span>
              </button>
```

The `requestLocationPermission()` function is triggered when the button is clicked. Remove the line `onclick=”requestLocationPermission()”` add the code `onload=”requestLocationPermission()”` to the line where the body attribute starts and head attribute ends, here’s a snippet:

```html
</head>
  <body onload="requestLocationPermission()">
```

If you have changed the default behaviour of the web app, you must also make relevant changes to the text that is displayed on the second page.
The reason for the default behaviour of the web app is, that there are a lot of men with disagreeable personality traits which results in denying most kinds of permission to apps and software in general. Disagreeable people may agree when they are provided with proper acknowledgement of the request[4][5].
## Acknowledgements
- I was inspired to make this project after a colleague of mine had a disheartening event. He was defrauded by a con artist and he disappeared.
- A huge thanks to [zSecurity](https://www.youtube.com/@zSecurity), an Ethical Hacker, and Youtuber, who unleashed the power of javascript and PHP.
- The credit for the frontend part of the project goes to [TeleportHQ](https://teleporthq.io/). Thanks to the drag-and-drop feature and also the complete code export feature for free is the best!
- Thanks to Microsoft’s Copilot who helped me tackle silly things.
## Reference
[1] Weir, Kirsten. “Is pornography addictive?” American Psychological Association, 1 April 2014, https://www.apa.org/monitor/2014/04/pornography. Accessed 29 May 2024.

[2] Hanseder, S.; Dantas, J.A.R. Males’ Lived Experience with Self-Perceived Pornography Addiction: A Qualitative Study of Problematic Porn Use. Int. J. Environ. Res. Public Health 2023, 20, 1497. https://doi.org/10.3390/ijerph20021497.

[3] Kirby, M. (2021), Pornography and its impact on the sexual health of men. Trends Urology & Men Health, 12: 6-10. https://doi.org/10.1002/tre.791.

[4] Tahaei, Mohammad, et al. “Stuck in the Permissions With You: Developer & End-User Perspectives on App Permissions & Their Privacy Ramifications.” CHI Conference on Human Factors in Computing Systems (CHI '23), April 23–28, 2023, Hamburg, Germany, 23-28 April 2023, https://arxiv.org/pdf/2301.06534v2. Accessed 1 June 2024.

[5] Tang, J.; Zhang, B.; Xiao, S. Examining the Intention of Authorization via Apps: Personality Traits and Expanded Privacy Calculus Perspectives. Behav. Sci. 2022, 12, 218. https://doi.org/10.3390/bs12070218.

## Licence
This project is licensed under the terms of the [GNU General Public License version 3](https://www.gnu.org/licenses/gpl-3.0).