GwaBaBa: first-version design
Prepared for Miss M · 26 December 2026 · Draft for your approval
Intent
GwaBaBa is a verified campus community where University of the Free State (UFS) students find study partners, gym partners, friends, communities and, only by choice, romance. It replaces scattered Facebook posts and WhatsApp groups. The aim, as I understand it, is real students using it from February 2027.
Goals and limits
Goals
• A student can sign up with a university email, choose categories, discover people, connect and chat.
• All four categories are in the first version.
• Any student can block or report, and a moderator can act on it.
• It feels warm, human-designed and good on a phone.
Not in the first version
• Payments or working Plus features (a “Coming soon” screen only).
• Group meetups.
• An advanced Trust Score.
• Google sign-in or other universities.
Must never happen
• Romantic approaches reaching someone through Study, Gym or Social.
• A swipe deck, fake numbers or buttons that pretend to work.
• A score presented as proof that someone is safe.
Constraints
• React, TypeScript, Vite, Tailwind and Supabase.
• Three brand colours (#845EC2, #20C997, #212529), Montserrat and Open Sans.
• Accessible, mobile-first and respectful of reduced motion.
• Privacy handling to be checked against POPIA.
Approaches considered
Approach	Gain	Cost
Build in the brief’s 20-step order	Easy to follow	Moderation arrives late
Thin working version, then polish (chosen)	Early testing of the whole journey	Looks plain at first
Design screens first	Good for showing people	Privacy problems surface late
You chose the second so that safety can be tested before design polish and before the public launch.
Build stages
Dates are my proposal.
Stage	What is done	Target
1. Thin journey	Sign-up, one category, connect, message, block, report, admin review	10 January
2. All categories	Onboarding, four categories, privacy rules, settings, safe zones	24 January
3. Polish and legal	Design, motion, accessibility, legal pages	31 January
4. Closed pilot	A small invited group uses all four categories; fix what they find	1 to 14 February
5. Open launch	Only if the launch checks pass	15 February
Rules agreed or proposed
Agreed
• Romantic is opt-in and only for students aged 18 or older.
• A named person moderates reports.
My proposals
• Sign-up asks for date of birth. It is self-declared, so it does not prove age.
• Romantic profiles are visible only to others who have turned Romantic on.
• Romantic asks who you are and who you want to meet. These answers stay private.
• A block works from any profile, applies to every category and hides both people from each otherde.
• Messages can be sent only on an accepted connection.
• The moderator sees only reported messages and their nearby context.
• The moderator can suspend an account.
• “Verified” means control of a university email, and the screen says so.
• Trust Score starts at 50, with up to 30 more points for a complete profile. Users cannot edit it.
Changes to the brief’s database
• Database access rules on every table, so category separation holds even if the screens are bypassed.
• Users cannot change their own admin, verification, Plus or score fields.
• Add date of birth, kept private, and a table for blocks.
• Limit connections to the four categories, with one per pair in each.
• Reports gain the reported message, an outcome (dismissed or action taken) and an escalated flag.
• Decide what happens to messages and reports when an account is deleted. As written, deletion would fail for users with connections, messages or reports.
Launch checks
• A student with Romantic off cannot be found or contacted through it, tested directly against the database.
• Block and report work from profiles, connections and messages.
• The moderator is named, with a cover person and an emergency contact route.
• Terms and Privacy Policy are in place and reviewed.
Left to the builder
Screen layouts, component structure, motion details, wording of empty and error states, and file organisation, all within the brief.
Still needed from you
1.  Who will moderate, and who covers for them?
2.  The exact UFS student email domain to allow.
3.  The legal text, or who will draft it.
4.  Who is building it, and how many hours a week they have. The dates above depend on this.
