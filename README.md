### Working notes on identity checks

I use FaceOnLive daily for KYC onboarding. Left side is what I run, right side is what I watch.

| What I run | What I watch |
|---|---|
| A selfie plus an ID document, matched and checked. | Very old documents that the reader struggles with. |
| Passports, national IDs, driver licences, residence permits. | Glare and cropped document photos. |
| Liveness checks that reject a photo of a photo or a screen replay. | Poor lighting on the selfie. |
| Face match between the selfie and the document portrait. | Identical twins, which can slip past a match. |
| AML, PEP and sanctions screening during onboarding. | Borderline cases, which go to manual review. |

I connect it to web and mobile apps through the API and SDK. When a check fails, I note the reason, so the next fix goes faster. The automatic result is a good first pass, but I still keep a person in the loop for the odd cases.

Tool I use every day: FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=amanmourya-sys)