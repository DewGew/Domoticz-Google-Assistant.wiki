- Use the [Actions on Google Console](https://console.actions.google.com/) to add a new project with a name of your choosing and click     - Create Project.
  - Click Home Control, then click Smart Home.
  - On the left navigation menu under SETUP, click on Invocation.
  - Add your App's name. Click Save.
  - Click 'Save'.

- Add Credentials
  - Navigate to the [Google Cloud Console API Manager](https://console.cloud.google.com/apis/credentials) for your project id.
  - Click 'Create credentials'
  - Click 'OAuth client ID'
  - Choose 'other'
  - Add name e.g. 'SMARTHOMEPROVIDERGOOGLECLIENTID'
  - Copy the client ID shown and insert it in `SMARTHOMEPROVIDERGOOGLECLIENTID` in config.py
  - Copy the client secret shown and insert it in `SMARTHOMEPROVIDEGOOGLECLIENTSECRET`in config.py

- Add Request Sync

  The Request Sync feature allows a cloud integration to send a request to the Home Graph to send a new SYNC request.
  - Navigate to the [Google Cloud Console API Manager](https://console.cloud.google.com/apis/credentials) for your project id.
  - Enable the HomeGraph API. This will be used to request a new sync and to report the state back to the HomeGraph.
  - Click Credentials
  - Click 'Create credentials'
  - Click 'API key'
  - Copy the API key shown and insert it in `SMARTHOMEPROVIDERAPIKEY` in config.py.

- Navigate back to the [Actions on Google Console](https://console.actions.google.com/).
  - On the left navigation menu under BUILD, click on Actions. Click on Add Your First Action and choose your app's language(s).
    Enter the URL for fulfillment, e.g. `https://[YOUR REVERSE PROXY URL]/smarthome`, click Done.
  - On the left navigation menu under ADVANCED OPTIONS, click on Account Linking.
  - Select No, I only want to allow account creation on my website. Click Next.
  - For Linking Type, select OAuth.
  - For Grant Type, select 'Authorization Code' for Grant Type.
  - Under Client Information, enter the client ID and secret from earlier.
  - Change Authorization URL to `https://[YOUR REVERSE PROXY URL]/oauth` (replace with your actual URL).
  - Change Token URL to `https://[YOUR REVERSE PROXY URL]/token` (replace with your actual URL).  
  - Do NOT check 'Google to transmit clientID and secret via HTTP basic auth header'.
  - Click 'Save' at the top right corner, then click 'Test' to generate a new draft version of the Test App.

[Next Start server](https://github.com/DewGew/Domoticz-Google-Assistant/wiki/Start-server)