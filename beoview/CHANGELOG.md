# Changelog

## 0.5.3

- Card: video works again with WebRTC Camera 3.7 and later. The card now signs the whole stream URL, so Home Assistant no longer refuses it with a 403 and the card no longer hangs on "Loading…" (#1).

## 0.5.2

- Log why a call ended when it ends outside Home Assistant: `call stopped by the intercom during <state>` or `call ended: cloud connection lost during <state>`. Short rings no longer go idle without a reason.

## 0.5.1

- Card: in Safari, dragging on the video frame no longer pushes the picture down over the quick replies.

## 0.5.0

First public release.

- Setup from your phone: open **Beoview** in the sidebar and photograph the QR code on the BWCM.01. No restart.
- Doorbell event, ringing and call-state sensors, door snapshot, answer / hang up / unlock buttons (MQTT discovery).
- Dashboard card installed and registered automatically; works with just `type: custom:beoview-camera`.
- Live video, two-way talk, open door.
- Quick replies: upload an audio file in the Beoview panel; it is converted, named after the file, and appears in the card. Dutch replies built in.
- Blueprints: push to one or more phones with Answer / Decline / Open door; cast the card to a Google display on a ring.
