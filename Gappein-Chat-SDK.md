# Gappein Chat SDK

## How to use the Chat SDK on its own?

This page will explain the different methods provided in the Gappein Chat SDK and its functionality 

## Method of `Gappein.kt`

### Initialize

```kotlin
   fun initialize()
```
This method will return the instance of Gappein Chat SDK.

## Methods of `ChatClient.kt`

### Set User

```kotlin
   fun setUser(user: User, token: String, onSuccess: (User) -> Unit, onError: (Exception) -> Unit)
```
This is used to return instance of the current User detail

### Send Message

```kotlin
   fun sendMessage(
        messageText: String,
        receiver: String,
        onSuccess: () -> Unit,
        onError: (Exception) -> Unit
    )
```
This is used to send text message.

### Send a File URI

```kotlin
   fun sendMessage(
        fileUri: Uri,
        receiver: String,
        onSuccess: () -> Unit,
        onProgress: (Int) -> Unit,
        onError: (Exception) -> Unit
    )
```
This is used to send a file URI.

### Get the User token

```kotlin
   fun getUserByToken(token: String, onSuccess: (User) -> Unit, onError: (Exception) -> Unit)
```
This is used to get the User for the respective token.

### Open/Create a new channel

```kotlin
    fun openOrCreateChannel(participantUserToken: String, onComplete: (channelId: String) -> Unit)
```
This is used to open/create a channel with given User.

### Get all channels

```kotlin
    fun getUserChannels(onSuccess: (List<Channel>) -> Unit)
```
This is used to get all channels of the current User.

### Get Messages per channel

```kotlin
    fun getMessages(channelId: String, onSuccess: (List<Message>) -> Unit)
```
This is used to get Messages for given channel.

### Get Users per channel

```kotlin
    fun getChannelUsers(channelId: String, onSuccess: (List<User>) -> Unit)
```
This is used to get Users for given channel.

### Get Recipient User of a channel

```kotlin
    fun getChannelRecipientUser(channelId: String, onSuccess: (User) -> Unit)
```
This is used to get the recipient User of a channel.

### Get Last Message of a channel

```kotlin
    fun getLastMessageFromChannel(channelId: String, onSuccess: (Message, User) -> Unit)
```
This is used to get last message in a channel.

### Check if User is online

```kotlin
    fun isUserOnline(token: String, onSuccess: (Boolean, String) -> Unit)
```
This is used to check whether a particular User is online.

### Set User online

```kotlin
    fun setUserOnline(token: String)
```
This is used to set the User online.


