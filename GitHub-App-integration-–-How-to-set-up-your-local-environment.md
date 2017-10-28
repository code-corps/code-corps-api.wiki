To work with GitHub integrations, our tests use mocks. That's not ideal and in most case, you'll likely want to also do some manual testing with the GitHub API itself.

For that, we need to do one major and a couple of minor things. We need to:

1. Set up a test GitHub App to work with.
2. Get the app keys and put them in an `.ENV` file in the `code-corps-api` project folder.
3. Get some of the app keys and also put them in the `config/environment.js` file in `code-corps-ember`
4. Setup some test repos to work with.
5. Setup Ultrahook to receive webhooks locally. 

# Set up a test GitHub App to work with

If you're currently signed in to GitHub, the interface to create a new app is reachable from https://github.com/settings/apps/new. 

If you want to reach it the old fashioned way, go to your profile settings, click "Github Apps" in the sidebar, then click "Register new GitHub App"

## Information to fill out

Most of the fields here, you can fill in whatever you'd like. Some, however, are important

- the `homepage url` needs to be https://localhost:4200
- the `user authorization callback url` needs to be http://localhost:4200/oauth/github

These two might change in the future. We would very much like them to stay the same, but you never know. 

We'll try to keep this document up to date, but generally, the `homepage url` needs to match whichever address you go to to access the `code-corps-ember` application when you run it using `ember s`.

Similarly, the `user authorization callback url` needs to match the oauth rout of the ember application. You can dig through the router to find out what it is, or, the easier approach, look into `code-corps-ember/config/environment.js`. The url is stored under `ENV.github.redirectUri`.

The `setup URL` should be set to the ember route for integration setup. We haven't decided on this yet at the moment of writing, but for now, you can set it to http://localhost:4200/oauth/github, same as the `user authorization callback url`

The `webhook URL` is also important. It needs to match up the API webhook route in your dev environment. At the moment, this url would be `https://localhost:4000/webhooks/github`. Again, this may change, but we'll strive for that not to happen and we'll try and keep this document up to date. 

If we fail on both counts, you can always figure it out on your own, by looking at `code-corps-api/web/router.ex`

Right now, we do not make use of the "webhooks secret" field, but it's likely we will in the future, so at that paint, we'll have to update this document.

## Permissions

At the moment of writing this, we make use of and require the following permissions

- Issues - Read & Write (Issues and Issue comments)

## Subscribe to events

- Issues 
- Issue comment

## Where can this app be installed

For your own testing and development, you should be fine with picking "only on this account". However, there may be specific test cases or features where you might be interested in doing more. 

Just consider "only on this account" the default for now.

## Submit

Once you fill out the information above, everything else you can fill out however you please. You might need to mess around with the title, since it needs to be unique.

When you figure it out and submit, you'll have created your app.

## Keys

Once you submit, you are left with an initial screen and a notification to generate your private key.

Before you do that, however, scroll to the bottom of that page and take note of your application client id and secret. You'll use both of these soon. 

Also, to the right, under the UI to upload a logo, you'll have an `APP ID` field. Take note of that to.

Now hit `generate private key` and you'll end up with a `.pem` file stored somewhere on your computer.

You now have a `.pem` file, a client id and a secret key. It's time for the next step.

# Set up environment for `code-corps-api`

Go to your `code-corps-api` project folder. If you've used environment variables working on this project before, then you already have an `.env` file in this folder. If you have not, you need to create it, and the quickest way to do that is to use our `.env.example` file, which is part of the github repo, by copying it over:

```
$> cp .env.example .env
```

If you have it, or you have just created it, open it up in your editor of choice. To it, add the following 3 values:

```
export GITHUB_APP_CLIENT_ID=<your app client id>
export GITHUB_APP_CLIENT_SECRET=<your app client secret>
export GITHUB_APP_ID=<your app id>
export GITHUB_APP_PEM=<base64 encoded contents of your pem file>
```

## How to get the `.pem` file contents

That `.pem` file you downloaded? Open it up in your editor of choice. Copy all of it's contents into your clipboard.

Now go to https://www.base64encode.org/ and paste it into the first text area. Hit encode and the API you get is the base64 content you need to set as your `GITHUB_APP_PEM`

Ok, the `code-corps-api` environment is now fully set up.

Before you run the API with `mix phoenix.server`, you still need to `source .env` from the console, so the keys will actually get added to your environment.

# Setting up `code-corps-ember` environment.

This one is much simpler. All you need to do is copy your app client id into `code-corps-ember/config/environment.js`, under `ENV.github.clientId` and you're good to go. 

Then, copy your actual app url into `environment.js` as well, under `ENV.github.appId` and `ENV.github.appUrl`. For example, since I named my app `IntegrationTesting`, it's url is `https://github.com/apps/integrationtesting`.

Now run `ember s` to.

# Setting up a test repo

Not much to say about this one. Go to your repository list and create a new github repository. It can be completely blank, since right now, all we're dealing with in installing the app, and then later, creating issues and comments.

# Setting up webhooks with ultrahook

If you've used ultrahook before, then you already have an API key and it's set up. Now all you need to do is, on your application setting page, set the webhook url to `http://github.<yournamespace>.ultrahook.com`.

If you haven't used it before, go to http://www.ultrahook.com/register. Fill out the information and follow the instructions.

Keep in mind that, for some reason, once you register and get your API key, there is no way to log back in and get another one, so the one you got, you need to store somewhere.

Once you do register, you get instructions on how to put your API key into `~/.ultrahook` and how to install the ultrahook gem. Do both:

```
echo "api_key: <your api key>" > ~/.ultrahook
gem install ultrahook
```

You should now be ready to start receiving webhooks. 


# Getting it all running

## Start everything

- In your first console tab, go to `code-corps-ember` and run `ember s`
- In your second console tab, go to `code-corps-api` and run `mix phoenix.server`
- In your third console tab, go to `code-corps-api` and run `ultrahook github http://api.lvh.me:4000/webhooks/github`

## Use it

- Navigate your browser to the ember app at `https://localhost:4200`
- Sign in as the seeded organization owning user provided by `code-corps-api`. Right now, this is `owner@codecorps.org` with the password `password`
- If this is a freshly seeded dev database, you did not connect your user account with github yet. To do so, go to your user profile settings or navigate straight to http://localhost:4200/settings/integrations and go through that process first.
- Once that part is done, navigate to the codecorps project page and basically mess around with the UI there, it's still in development.

Really, that's all we can do right now. Once we add more features such as task and issue sync, we will be able to do more.