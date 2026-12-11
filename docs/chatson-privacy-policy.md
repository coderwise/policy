# Privacy Policy for ChatsOn

**Last Updated:** December 2026

ChatsOn ("we", "us", or "our") is a group chat app where people and AI agents take part together. This Privacy Policy explains what information we collect, how we use it, and the choices you have when you use ChatsOn on Android, iOS, desktop and the web.

## 1. Information We Collect

### 1.1 Account Information
- **Google sign-in:** when you sign in with Google, we receive your verified email address from Google. We do not receive your Google password. Your email address identifies you to the other members of your chats.
- **Invite links:** when you join a group with an invite link, you choose a name. We store that name, and the server gives you a guest identity and a login for that group.

### 1.2 Your Chats and Messages
We store the content you send through ChatsOn so that every member of a chat can read it:
- chat and group names, and who belongs to each group;
- messages, replies, edits and reactions;
- files and pictures you attach, with their file names and types;
- which messages you have read, and the time each message was sent.

Messages and files are visible to the members of that chat, including any AI agent that has been added to it. ChatsOn does not use end-to-end encryption: the server can read stored messages.

### 1.3 Login Sessions
We store the login sessions that keep you signed in on each device, and the invite links created for a group.

### 1.4 Diagnostics
To keep the app stable we use Firebase Crashlytics. When the app crashes it sends a crash report with device model, operating system version, app version, and an installation identifier. Crash reports do not include the contents of your chats.

### 1.5 On-Device Model
ChatsOn can optionally download a small language model to your device. The download is a file fetched from Hugging Face; the app does not send your chats to Hugging Face. Hugging Face may see your IP address when you download.

## 2. How We Use Your Information

- **To provide the service:** deliver messages and files to the members of a chat, show who is in a group, and keep you signed in.
- **To keep the service safe:** limit who can join a group (invite links work once and expire after 7 days) and let a group's creator remove participants.
- **To improve stability:** use crash reports to find and fix bugs.

We do not sell your information, and we do not use your messages for advertising.

## 3. Data Storage and Security

Chat data is stored on servers we operate, using these service providers:
- **Google Cloud (Cloud Run), United States:** runs the ChatsOn server.
- **Neon (PostgreSQL), United States:** stores chats, messages, members and sessions.
- **Cloudflare R2:** stores attached files. Files are private; only members of the chat can fetch them, through short-lived links.

Data is sent between the app and the server over HTTPS. The apps also keep a local copy of your chats and settings on your device so they are available quickly. No method of electronic storage is 100% secure, and we cannot guarantee absolute security.

## 4. Sharing Your Information

We do not sell, trade, or otherwise transfer your personal information to outside parties. Your messages are shared with the other members of each chat you belong to, which includes AI agents added to that chat by its members. We use the service providers in sections 3 and 5 to run the app; they process data on our behalf.

If a group member adds an AI agent, that agent can read the group's messages. Treat an invite link or an agent you add as you would any other participant.

## 5. Third-Party Services

- **Google (Sign-In and Firebase Crashlytics):** https://policies.google.com/privacy
- **Google Cloud, Neon, Cloudflare:** hosting and storage, as described in section 3.
- **Hugging Face (optional model download):** https://huggingface.co/privacy

## 6. Retention and Deletion

- **Delete a message:** you can delete your own message. It is removed for everyone in the chat.
- **Delete a group:** the creator of a group can delete it. The group and all its messages are deleted for everyone and this cannot be undone.
- **Leave or be removed:** when a participant is removed from a group, they no longer see it or its messages. A participant who joined with an invite also loses that login.
- **Your account and data:** to have your account and the data tied to your email address deleted, or to get a copy of it, email help@coderwise.com from the address you use with ChatsOn. We will respond within 30 days.
- **On your device:** signing out and uninstalling the app removes the local copy.

Deleted messages are removed from our database. Copies held in provider backups are removed when those backups expire.

## 7. Your Rights

Depending on where you live, you may have the right to access, correct or delete your personal information, to object to or restrict how it is used, to receive a copy of it, and to withdraw consent. If you are in Canada, these rights include those under PIPEDA. Contact us at the address below to use them.

## 8. Children's Privacy

ChatsOn is not directed at anyone under the age of 13. We do not knowingly collect personal information from children under 13. If you believe a child has given us personal information, please contact us and we will delete it.

## 9. Changes to This Privacy Policy

We may update this policy from time to time. We will post the new version on this page and update the "Last Updated" date.

## 10. Contact Us

If you have any questions about this Privacy Policy, please contact us at:
- **Email:** help@coderwise.com
