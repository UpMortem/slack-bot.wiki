1. Create a new slack app from an app manifest file under customers organization.
<img width="425" alt="image" src="https://user-images.githubusercontent.com/15027870/218860230-a8c4c679-fe75-45cc-a6bc-25229dd1610b.png">

2. Choose org from dropdown if needed and paste the following content in the manifest. Hit Create button
<img width="425" alt="image" src="https://user-images.githubusercontent.com/15027870/218860631-6ffd3a66-463e-4c90-85f9-701ba69d3bb5.png">

```
{
    "display_information": {
        "name": "Haly"
    },
    "features": {
{
    "display_information": {
        "name": "Haly"
    },
    "features": {
        "app_home": {
            "home_tab_enabled": false,
            "messages_tab_enabled": true,
            "messages_tab_read_only_enabled": false
        },
        "bot_user": {
            "display_name": "Haly",
            "always_online": false
        }
    },
    "oauth_config": {
        "scopes": {
            "bot": [
                "app_mentions:read",
                "channels:history",
                "chat:write",
                "groups:history",
                "im:history",
                "im:read",
                "im:write",
                "mpim:history",
                "mpim:read",
                "mpim:write",
                "users:read",
                "groups:write"
            ]
        }
    },
    "settings": {
        "event_subscriptions": {
            "request_url": "https://tbd.com/slack/events",
            "bot_events": [
                "app_mention",
                "message.im"
            ]
        },
        "org_deploy_enabled": false,
        "socket_mode_enabled": false,
        "token_rotation_enabled": false
    }
}
        "bot_user": {
            "display_name": "Haly",
            "always_online": false
        }
    },
    "oauth_config": {
        "scopes": {
            "bot": [
                "app_mentions:read",
                "channels:history",
                "chat:write",
                "groups:history",
                "im:history",
                "im:read",
                "im:write",
                "mpim:history",
                "mpim:read",
                "mpim:write",
                "users:read",
                "groups:write"
            ]
        }
    },
    "settings": {
        "event_subscriptions": {
            "request_url": "https://tbd.upmortem.com/slack/events",
            "bot_events": [
                "app_mention",
                "message.im"
            ]
        },
        "org_deploy_enabled": false,
        "socket_mode_enabled": false,
        "token_rotation_enabled": false
    }
}
```

3. Select `Basic information` tab from the left nav bar, scroll down and make sure to note down signing secret or atleast remember where to get it again. 
<img width="711" alt="image" src="https://user-images.githubusercontent.com/15027870/218861139-fa549cce-73e0-457c-ba00-a3cdb96372c5.png">

4. Next, select `OAuth & Permissions` tab from the left nav bar, under `OAuth Tokens for Your Workspace` section, hit `Install to Workspace` and follow the instructions there.
<img width="652" alt="image" src="https://user-images.githubusercontent.com/15027870/218863134-e9d7badc-0442-4c09-9417-d6e8e0267c6b.png">

5. After installing, you will find a Bot user OAuth token
<img width="670" alt="image" src="https://user-images.githubusercontent.com/15027870/218863384-3a571bc8-0979-486d-930b-e17be6173881.png">
Copy this or remember where to find it.

6. Get customers openai key from https://platform.openai.com/overview

7. [Engineering or Devops can do this]Create a new CloudRun deployment of haly slack-bot, provision three secrets after obtaining them from customer. We wouldn't need the first 
   two keys if we weren't side-loading.
     * `SLACK_BOT_TOKEN`
     * `SLACK_SIGNING_SECRET`
     * `OPENAI_API_KEY`
     
    You can copy config from existing deployment. Only change service name and secrets sections. Add secrets copied above into google KMS first. Go to cloud DNS and add a new routing rule to this service. Create a new load balancer routing rule to talk to this new service.

8. Once you add the routing url, grab your url and paste it back into the manifest file by going to `App manifest tab` in your slack admin site. Replace `tbd.com` with the url. Save.

9. click Verify this url from the alert banner on top.

10. you should be able to talk to haly in our clients slack org