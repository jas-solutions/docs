# 2026-12-24 The x-mas restart

Managed to get the argocd pods running. Unfortunately this is not the declarative IaC way to get things done but the pragmatic one.
After an extent ping pong with AI I decided from scratch again.
From scratch more or less. Terraform config will stay the same.
But the init command is gonna get some new flags on it: `--disable=traefik` and `--disable=servicelb`.
That means on the second run I'm going to declare the ressources of the gateway api, webserver and the load balancer manually inside the `infra` repo. Was a bit disappointed from AIs performance cuz I mentioned several times what is important to me: Learning, declarative design - isn't that hard, is it?
Learned that you can load a lot more providers into terraform form start. Helm for example had to be installed imperatively via terminal. that can be done by terraform itself. It feels a little more like art than science to decide what to pack into the terraform state and what to save inside the `infra` repo. You can argue that a cluster without a webserver, gateway and loadbalancer is not able to fulfill its purpose, but you can modify it with updates or exchange them with other tools thinking about nginx and traefik.