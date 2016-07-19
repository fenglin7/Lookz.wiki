Welcome to the Lookz wiki!

## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
Lookz at it’s core is a wardrobe organization app. It helps you keep track of your clothes and helps you manage nice outfit combinations of clothes you have.
Added feature is a outfit sharing function where you can share your nice combinations of clothes with other people and browse other people’s nice combination of clothes.
(Added feature would not be developed as part of the MVP due to time constraint)


#### Audience
The app is mainly targetted at savvy young people who have too much clothes that they cant keep track of.  Mostly people between 16-35 who are interested in how they look with too much clothes. They would likely use the app everyday before they go out. They can also browse apps when they are on the go anytime of the day.

#### Experience
As a normal user, I want to be able to take photos to add to my wardrobe collection and I can browse generated outfits. I want to feel delighted to new clothes combinations that my wardrobe offer.
As a power user, I want to not just do what the normal user does but also find out what my friend’s wardrobe collection is, what their outfit combinations look like and also let them know what my outfits look like. While browsing I would like to know what brands of clothes others are wearing and replicate that look in my own means.


[Back to top ^](#)

---

### Technical

#### Screens
* Lookz Tab [Home Screen]
  * Home page with all your saved looks
  * Browse new Looks [screen with swipe gesture]
  * Save Looks with additional Info
* Wardrobe Tab
  * Wardrobe Table view
  * Wardrobe individual Item View
* Camera Tab
  * Acts as a button to take Photo
  * UIImagePicker page with custom overlay
  * Save Cropped Photo

#### External services
Currently just Parse

#### Views, View Controllers, and other Classes
* Views
  * ClothingViewCell
  * ClothingView
  * CustomCameraOverlayView
  * LookViewCell
  * LookView
  * NewLookView

* View Controllers
  * TabViewController
  * PhotoTakingController
  * WardrobeViewController
  * LookViewController

* Other Classes
  * PhotoTakingHelper
  * ParseHelper


#### Data models
  * User
  * Look
  * Clothing

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* Complete Photo Taking Feature
  * Take a photo with a custom overlay of a shirt template - 1 week
  * Save photo to parse server - 2 days
* Complete Wardrobe Browsing Feature
  * Retrieve Clothing Photos - 2 days
  * Display Clothing Items in a table view - 1 day
  * Look at the clothing in depth - 1 day
* Complete Lookz Management Feature
  * Generate randomized Looks with user content 1 day
  * Save Generated Looks - 1 day
  * View Generated Looks as a collection in a container view - 1 day
  * View individual saved Looks - 1 day

* Buffer days = weekends

#### Week 2
_finishing a usable build_
* Complete Photo Taking Feature
* Complete Wardrobe Browsing Feature
* Complete Lookz Management Feature

#### Week 3
_starting the polish_
* Get a nice template and apply template

#### Week 4
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]
* finish application and submit on App Store

[Back to top ^](#)