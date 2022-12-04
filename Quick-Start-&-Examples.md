## Quick Start

Before we start, the AuthCRED authentication system needs to be explained how it works. It's pretty similar to WordPress but the password is randomized by default so there's no password input when registering, instead, AuthCRED will send email confirmation + ask the user to set their password.

### Getting Started

First, you need to set up the MyCRED first then AuthCRED. To do so please follow MyCRED documentation or below guide, after that find `AuthCRED` in the WordPress sidebar menu.

### Setup MyCRED

Before we go into this, the setup is based on personal preference so feel free to do changes differently from those shown and other settings in the guide later.

1. Find `MyCRED` in the menu and open the page

   ![image](https://user-images.githubusercontent.com/34362833/204958663-e2e59c71-3d73-4318-bff5-fddcbb3a4d4b.png)

2. Expand the `buyCRED` by clicking it and follow those given the red line.
   
   **Note:** AuthCRED work best when you select `Popup` as the checkout
   ![image](https://user-images.githubusercontent.com/34362833/204958917-be687317-b1eb-41a4-898f-fd056e82ab35.png)

3. Collapse the `buyCRED` and expand the `Sell Content` and follow those given red lines.

   Mark the checkbox that you will use for selling advanced chapters. In this example: we choose `Posts`
   ![image](https://user-images.githubusercontent.com/34362833/204959694-c6eea1ff-92ca-4bc9-bf13-0a29785c56b2.png)

4. Save the settings by clicking `Update Settings` at the bottom of page
5. Now, go to `buyCred Gateways` submenu under `myCRED` menu then expand `Paypal Payments Standard` and customize the value to your own liking
   
   ![image](https://user-images.githubusercontent.com/34362833/204960091-a62059ed-efda-4944-8e11-dc748368b74d.png) ![image](https://user-images.githubusercontent.com/34362833/204960305-75a43fe6-8d07-4818-b824-402e98eadbf6.png)

### Setup AuthCRED

Now, let's set up the AuthCRED by finding `AuthCRED` in WordPress dashboard menu, and configure them to your own preference. If you wanted an in-depth explanation of each of those setting, please go to [Settings](https://github.com/iniznet/authcred/wiki/Settings)

### Create a locked chapter or advanced chapter

We want to create a locked chapter that should be published within 3 days or a specific date. So let's start by creating a new chapter first, then you should able to see there's a new widget called `Sell Content` and do as below.

![image](https://user-images.githubusercontent.com/34362833/205094115-14be3e76-b8b3-4ccc-a399-cb5b31be0a32.png)

Then set the scheduled date, in this case, we want it on 3 December. Click `OK` and finally click the `Schedule` button!

![image](https://user-images.githubusercontent.com/34362833/205094284-c9a3eca1-a6d3-4ceb-bc99-01e5c5ab9330.png)

Try to log in as a normal user and you should have this,

![image](https://user-images.githubusercontent.com/34362833/205095393-f2074366-0e83-400c-a4a0-dc5493a06660.png)

If you didn't see that, it may be because the user doesn't have enough points to pay in this case go to `Users` in WordPress Dashboard and adjust the user balance,

![image](https://user-images.githubusercontent.com/34362833/205095804-f623c6a8-8c2d-4711-802d-e30ddc9ba947.png)


## Examples

Shortcodes written below will not be explained properly, please go to [Available Shortcodes](https://github.com/iniznet/authcred/wiki/Available-Shortcodes) for an in-depth explanation.

### Create register, login, forgot password, and change password page

Now that you've done both setups. Let's start by creating 4 normal pages first because we need their ID later, then putting the respective shortcodes below,

Register:
```md
[authcred login_id="8974" type="register"][/authcred]
```
![image](https://user-images.githubusercontent.com/34362833/204982450-70c4a529-92e6-4ba5-8d6c-d206eac93825.png)


Login:
```md
[authcred register_id="8972" forgot_id="8976" type="login"][/authcred]
```

Forgot Password:
```md
[authcred register_id="8972" type="forgot"][/authcred]
```

Change Password:
```md
[authcred type="change"][/authcred]
```

### Create top up page

Let's start by creating a normal page and putting the shortcode below,

**Note:** You can put multiple of the shortcode. Remove the new line if the layout breaking.
```md
[authcred-buy gateway="paypal-standard" amount=10 title="Point Title" btn_label="Buy 10 Points"]This is "Point Title" points that will unlock your path to advanced chapters[/authcred-buy]
[authcred-buy gateway="paypal-standard" amount=30 title="Point Title" btn_label="Buy 30 Points"]This is "Point Title" points that will unlock your path to advanced chapters[/authcred-buy]
```
![image](https://user-images.githubusercontent.com/34362833/204962467-84fbbda3-e2be-441f-8659-ba5a3618dd37.png)

Psst, since [v1.3.0](https://github.com/iniznet/authcred/releases/tag/v1.3.0) was released, you're now able to add your own custom cost in the built-in mycred `mycred_buy` shortcode by adding `cost` argument.
```md
[mycred_buy gateway="paypal-standard" amount="60" gift_to="author" cost=1]Buy This Author 60 Points[/mycred_buy]
```
![image](https://user-images.githubusercontent.com/34362833/205493389-5f69b089-fdf5-4ba4-854d-a6c08c15def4.png)


The plugin also has the custom design of `mycred_buy_form`,
```md
[authcred-buy-dynamic gateway="paypal-standard" title="Point Title" btn_label="Buy Points"]This is "Point Title" points that will unlock your path to advanced chapters[/authcred-buy-dynamic]
```
![image](https://user-images.githubusercontent.com/34362833/205492522-b037587b-b3be-4798-b80e-f4226f78f104.png)


### Create user icon, balance, login, and logout link navigation

We're at last step is to create a menu item navigation where people can see their balance, top up, log in, and log out. To do so by going to `Appearance` > `Menus` > Select the menu you want to create.

You can create a menu item by this widget,

![image](https://user-images.githubusercontent.com/34362833/204965587-fac26407-7707-4408-8175-386d0834d9b1.png)

Then configure them as below,

**Note:** Putting the point balance shortcode on top of the Top Up page menu item is a personal preference, you can split them into two to look clearer.

![image](https://user-images.githubusercontent.com/34362833/204965535-643faad0-b6a6-4437-a4c0-54e9553a6a9f.png)

### Using Table of Contents shortcode

```md
[authcred-toc category="series-a" replace="Series A" prepend="Chapter " lock="icon"]
```

![image](https://user-images.githubusercontent.com/34362833/205492618-0a448ffb-5f25-49dd-8cc7-b3be460e0759.png)
