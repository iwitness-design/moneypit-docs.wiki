**These settings are only available on the production site to prevent sync issues with Megaphone.**

## Automatic Sync with Megaphone
_The code for the following functionality can be found in https://github.com/iwitness-design/moneypit/tree/master/wp-content/themes/moneypit/inc/Podcast_

### From Megaphone
Every hour MoneyPit.com will automatically pull episodes from Megaphone that have been modified in the past week. The process runs ever hour to catch any changes that have been made. When a change has been made or a new episode has been added, MoneyPit.com will pull the episode information and will sync the following information:

* Episode Title => Post Title & stored to meta > `radio_title`
* Episode Summary => Post Excerpt
* Episode Podcast => Post Category
* Episode Data => stored to meta > `megaphone_data`
* Episode ID => stored to meta > `megaphone_id`
* Episode download URL => stored to meta > `radio_code'

### To Megaphone
When a podcast episode is updated in WordPress, the information will sync back to Megaphone. These are the fields that are synced:

* Post Title => Episode Title
* Post Excerpt => Episode Summary
* Post ID => Episode External ID

## Manual Sync
The above sync can be triggered manually by going to Posts > Podcasts and then checking the "Fetch Episodes" checkbox and saving.

![Trigger Sync](https://cl.ly/3u1b3c3H2J1R/[e6e6fd22d049af4f8eb5764a7609261a]_Image%202018-05-29%20at%2010.40.47%20AM.png)
