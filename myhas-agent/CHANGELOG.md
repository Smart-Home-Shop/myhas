# Changelog

## 0.7.1

- The app now connects to a Home Assistant that serves HTTPS, for example
  with its own certificate or a self-signed one. It skips the certificate
  check only for Home Assistant on its own host, after it has checked that
  the address answers like Home Assistant. The connection to myhas.io still
  checks its certificate.
- Pressing Install right after Home Assistant refused an update no longer
  says that another install is busy.

## 0.7.0

- You can install updates from the portal. Open the myhas.io page in the
  Home Assistant sidebar and turn on **Allow updates from myhas.io**. It is
  off until you turn it on. Only the owner of the instance gets the Install
  buttons in the portal.
- The app installs only updates that Home Assistant already offers.
  Home Assistant makes no backup first, the same as its own Update button.

## 0.6.0

- The portal now shows which updates are waiting in Home Assistant: Home
  Assistant itself, the operating system, the apps and other integrations.
  The instance list shows how many, and the instance page lists them.

## 0.5.0

- The agent finds Home Assistant by itself, also when Home Assistant
  listens on another port than 8123 (for example 80). It checks that the
  address really is Home Assistant before it sends anything there.
- The portal now shows when Home Assistant doesn't trust the agent or the
  agent can't reach it, not only "online".
- The **Server URL** option is gone: the app always uses myhas.io.

## 0.4.1

- Fix it for me works now. In 0.4.0, Home Assistant refused the change
  ("not a valid option at 'config.created_at'").

## 0.4.0

- **Fix it for me:** while Home Assistant doesn't trust the agent yet, the
  status page has a button that sets it up for you. Home Assistant restarts
  once; if it asks you to confirm the new HTTP server settings, select
  **Confirm**.
- The app now asks for access to the Home Assistant API for this, so Home
  Assistant shows a lower security rating for it. Only the agent uses this
  access, inside the app: myhas.io can't use it.

## 0.3.0

- When you change the address of your Home Assistant in the portal, the
  agent connects again at once and shows the new address.

## 0.2.0

- The app is now called **myhas.io** in Home Assistant and in the sidebar.
- A friendlier status page: one clear button for each step (claim, open
  remotely, open the network settings), and the version at the top.
- The page says **Almost there** until Home Assistant trusts the agent, and
  the warning goes away by itself within a minute after you fix it.

## 0.1.1

- The images of the agent are now `ghcr.io/smart-home-shop/myhas-agent-*`.
  The agent itself does not change.

## 0.1.0

- The first version of the agent: one outbound connection to myhas.io,
  pairing with a claim code, remote access to the Home Assistant web
  interface (HTTP and WebSocket), and a status page in the sidebar.
