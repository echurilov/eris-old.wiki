# Components
* `Root`
  * `App`
    * (main component goes here)

Routes in `app`
* `/`
  * when not logged in
    * `NavBar`
    * `Splash`
    * `Footer`
  * when logged in
    * `Header`
    * `ServerIndex`
      * `ServerIndexItem`
* `/login`
  * `SessionForm`
* `/register`
  * `SessionForm`
* `/channels/@me`
  * `FriendIndex`
  * will just display all users until friendship is implemented
* `/channels/@me/:channelId`
  * `Header`
  * `MessageIndex`
    * `MessageIndexItem`
  * `MessageForm`
  * `MemberIndex`
    * `MemberIndexItem`
* `channels/:serverId/:channelId`
  * `Header`
  * `ChannelIndex`
    * `ChannelIndexItem`
  * `MessageIndex`
    * `MessageIndexItem`
  * `MessageForm`
  * `MemberIndex`
    * `MemberIndexItem`