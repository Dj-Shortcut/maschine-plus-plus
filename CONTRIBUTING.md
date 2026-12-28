# Contributing to Maschine++

You can help shape the instrument from a single observation. You do not need a build to comment on the demo.

## Start with one issue

Search for an existing discussion first. In **Issues → New issue**, pick the closest form.

| I want to… | Choose |
| --- | --- |
| Report something that went wrong | Report a bug |
| Save a button press or make a state easier to see | Improve quality of life |
| Fix a label or help with another language | Improve a translation |
| Help get the instrument running on my machine | Help with a Windows or Linux port |
| Propose a new musical workflow or an independent prototype | Suggest a feature or prototype |

For example, “When I return from the mixer, I want the browser to reopen on the record I was just previewing. Right now I have to scroll back through the crate.” A timecode from the demo is helpful.

## What gets priority in review

Bug fixes, quality-of-life improvements, translations and small Windows or Linux milestones get priority. Keep the change focused, say how you checked it and show that existing controls and playback still work. Changes that affect a controller or an audio device need a check on the relevant setup. Andy Arijs makes the final merge decision.

- **Public pull requests** can improve the documentation, translations of these pages and issue forms. Keep one change per pull request. Open a translation issue first for a new language page so we can agree on its filename and add just that path to the list of allowed files.
- **Application changes** start with a proposal. If we agree on the scope, we can arrange a private way to work together. Keep implementation details and patches out of public issues and pull requests.
- **Write for a public audience.** The preview may become public later. Use a description, invented track names and a short reproduction. Keep recordings, sound libraries, private paths, credentials, serial numbers and raw logs off GitHub.

## Separate forks

If you have built something useful that takes Maschine++ in a different direction, tell me what it does and who would use it. Tick the separate-fork option in the feature form if you want to maintain that version yourself.

I may offer a separate fork case by case. We would first agree privately on its scope, who maintains it, access, credit and what may be shared. Until then, the application source stays internal. Forking this repository copies only the preview materials. A star, issue or accepted change does not grant application source access or permission to publish a separate build.
