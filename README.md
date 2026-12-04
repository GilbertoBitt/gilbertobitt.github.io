### Field notes: identity checks in production

These are my working notes from running KYC onboarding through FaceOnLive.

**What I use it for**
A selfie plus an ID document, matched and checked. Passport, national ID, driver licence and residence permit all go through one flow. I call it from the API or SDK in web and mobile builds.

**What holds up**
- Liveness rejects a photo of a photo and a screen replay.
- Face match between the selfie and the document portrait was easy to wire in.
- AML, PEP and sanctions screening sits in the same onboarding step, so I maintain one flow instead of two.

**What still trips**
- Very old documents.
- Glare, cropped photos and poor lighting.
- Identical twins.

Because of that, manual review stays in the loop. I keep a list of borderline cases and read them by hand.

**Habits**
- Ask users to step away from windows before photographing the document.
- Write retry messages that name the actual problem.

Tool behind these notes: FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=GilbertoBitt)