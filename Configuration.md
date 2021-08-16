# Table of contents

## Setting up weather (recommended)
In the near future, there will be an option to disable the weather in case you do not want to. For now, it will just be 0 degrees until configured.

Step 1: apply for a (free) API key [here](https://openweathermap.org/api). The API key will be emailed to you.
Step 2: in `update.js`, insert your api key into `const apiKey = 'key here'`.
Step 3: Visit [this website](`https://openweathermap.org/find) and search for your desired city. After you find it, take a look in the URL bar to find the id of the city. For example, if your url is `https://openweathermap.org/city/6094817`, your city id is 6094817.
Step 4: in `update.js`, insert your city id into `const cityId = 0`. Replace 0 with your city id.
Step 5: Change the `const unit = 'metric'` line to 'imperial' if you would like to use imperial time. *TIP: Only the USA, Liberia, and Myanmar use imperial time. For every other country, you will probably want to use metric.*

## Setting up time (recommended)
Your time is configured automatically based on your system timezone. The only thing you will need to configure is changing between 24H (e.g. 22:00) and 12H (e.g. 1:05 p.m.).

By default, startt uses 12H time. This option can be toggled in the `update.js` file.

In the function `updateTime`, there is a commented out line that says "// use24hTime(date);" which should be uncommented to use 24H time. Make sure that only one of these lines are uncommented at a time, or something may break.

## Changing background (optional)
In `styles.css` there is a property that sets the background image under the `body` selector. Change this URL to an image of your liking. **NOTE: do not confuse this with --img-url! --img-url is used for the weather icon.**

## Changing font (optional)
In `styles.css` there is a property that sets the font under the `body` selector. Change this to your liking.

# Changing search engine (optional)
In the `app.js` file, look for a method call to `window.open`. Change the URL to the query URL for the search engine of your choice. You can find this by searching something using that search engine and looking at the URL it brought you to. Usually it will be something like `somesite.com&q=your+search+here`. Please ommit your search term when replacing the URL.

# Change colours (optional)
TODO: Write a separate wiki page on configuring colours. These will probably be moved into a separate CSS variables file. For now, you will have to manually go through `styles.css`. PYWAL SUPPORT COMING SOON :DD