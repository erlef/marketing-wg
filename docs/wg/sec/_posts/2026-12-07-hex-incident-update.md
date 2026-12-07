---
title: "Follow up: Hex Security Incident"
description: Details on how it happened.
author: Dan Janowski
description_image: /assets/images/tpi/hex.svg
image: /assets/images/tpi/hex-1200-border.png
---
The Hex team has released a [new blog article](https://hex.pm/blog/security-incident-follow-up) including details on how the Hex security incident unfolded, its origin, actions, responses, what was exposed, and other details. Most important is a description of the underlying bug, which everyone should read. It involves Elixir Protocols, which are common enough. It is not that Protocols are inherently dangerous or bad. But the importance of external data sanitation, validation, and deserialization, in this case becoming Structs, are the problem parameters.
