Component Hierarchy

* Root
*     App
*         NavBar (LeftSideBar)
*         Main Page
*         Footer
*         TopBar

* SessionFormContainer + SessionForm
*     routes: log in and sign up
*     state: errors.login

* NavBar(LeftSideBar)
*     Components:
*         SessionButtonsContainer + SessionButtons
*             State: session
*         ChannelsContainer+ChannelsButtons
*             State: ?
*         DirectMessageContainer+DirectMessageButtons

* Message/ThreadIndexContainer + Message/ThreadIndex
*     State: message, users
*     Components:
*         MessageIndexItem

* MessageFormContainer + MessageForm
*     Route: /#/message/new
*     State:errors.messageFrom
*     Bottom bar/text input?

* TopBar
*     Components:
*         MemberIndex? 
*         Search?
