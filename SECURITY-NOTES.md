# VanCode — security and deployment notes

## Account deletion

The legal-security-review branch now queries the Firestore collection group named jogadores and deletes every matching weekly ranking document in batches, then deletes players and progress, before deleting the Firebase Authentication user. If Auth requires recent login, the user is asked to reauthenticate and repeat the operation if necessary.

The collection-group scan reads the weekly ranking documents (currently public by rule) and filters by document ID because legacy records do not contain a uid field. This is correct for the current data model but reads the full weekly ranking history; if the dataset grows substantially, migrate to a trusted server-side deletion function or maintain a per-user week index. The existing firestore.rules file already allows public reads and owner-only deletes; this PR does not modify that file. Confirm that the rules currently published in Firebase match the repository version before relying on the deletion flow.

## Ranking integrity

The existing Firestore rules cap the XP increase per individual write, but that is not a complete anti-cheat mechanism: a client can make repeated writes and the browser controls the progress state. Do not describe the ranking as tamper-proof. A reliable solution requires moving XP awards to a trusted server/Cloud Function that validates lesson completion and applies transactional limits. This repository currently has no such trusted scoring backend.

## Privacy and minors

The privacy notice now names the main technical processors visible in the project (Firebase/Google, Vercel Analytics, Google Fonts and jsDelivr/Pyodide) and explains that the Google Family Link feature does not replace the operator's duties under Brazilian law. The team must still confirm the production configuration, the legal basis, the best-interest safeguards and a working contact channel before launch.

## Deployment checklist

- Publish the updated Firestore rules.
- Test account deletion with accounts that have ranking documents from multiple previous weeks.
- Test deletion when Google requires recent authentication.
- Verify the public ranking no longer contains the deleted profile.
- Test with a staging Firebase project before production.
- Have the responsible organization review the Terms and Privacy notice, especially the processing of children's and adolescents' data.
