<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/signature-dark.svg">
  <img src="assets/signature-light.svg" width="100%" alt="Mohamed Hmidouch, written by the sound bars of two voices in a call">
</picture>

# I build backends that listen.

I'm Mohamed, a Java backend developer from Tangier, Morocco. I work with Spring Boot, and I add AI where it does a real job.

<a href="https://www.linkedin.com/in/mohamed-hmidouch-7054bb275"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" height="36" alt="LinkedIn"></picture></a>&nbsp;
<a href="https://djaj-bladi-front.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-djajbladi-dark.svg"><img src="assets/btn-djajbladi-light.svg" height="36" alt="DjajBladi, live"></picture></a>&nbsp;
<a href="https://github.com/Mohamed-Hmidouch?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-repos-dark.svg"><img src="assets/btn-repos-light.svg" height="36" alt="All my code"></picture></a>

<br>

<p>
<a href="https://github.com/Mohamed-Hmidouch/recoveryai">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/recover-dark.svg">
  <img src="assets/recover-light.svg" width="100%" alt="RECOVER IA, from a recorded call to a promise to pay. An agent speaks French, the client answers in darija, and the app proposes a promise: 28 July 2026, 2000 MAD, by bank transfer, waiting for approval">
</picture>
</a>
</p>

**RECOVER IA** takes a debt-collection call in French, darija or both. It writes down who said what, finds the promise to pay with its amount and date, then waits for a person to approve it.

The call never leaves the machine: faster-whisper writes the text, pyannote separates the voices, and Atlas-Chat-9B translates and summarises. The cooperation score comes from plain Python rules, not from the model.

I built all three parts: the [orchestrator](https://github.com/Mohamed-Hmidouch/recoveryai) (Spring Boot, RabbitMQ, Keycloak), the [AI worker](https://github.com/Mohamed-Hmidouch/recovery-worker) (Python) and the [console](https://github.com/Mohamed-Hmidouch/recover-front) (Angular).

<br>

<p>
<a href="https://djaj-bladi-front.vercel.app">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/djajbladi-dark.svg">
  <img src="assets/djajbladi-light.svg" width="100%" alt="DjajBladi, a poultry farm from chick to sale. The name is spelled in grain, a hen pecks at it, next to the home page of the site">
</picture>
</a>
</p>

**DjajBladi** runs a poultry farm. Workers log feed and deaths, vets follow health and vaccines, and the owner sees what each batch costs and earns. Spring Boot and PostgreSQL behind, Next.js in front.

[Open the site](https://djaj-bladi-front.vercel.app) · [API code](https://github.com/Mohamed-Hmidouch/djajBladi) · [Front-end code](https://github.com/Mohamed-Hmidouch/djajBladiFront)

<br>

<p>
<a href="https://github.com/Mohamed-Hmidouch/AgencyVa">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agencyva-dark.svg">
  <img src="assets/agencyva-light.svg" width="100%" alt="AgencyVa, a travel site and the back office behind it. The home page shows a road in the High Atlas and the words: Prendre la route, rester longtemps">
</picture>
</a>
</p>

**AgencyVa** is the front end of a travel agency, in Angular: a public site for travellers, and a back office for clients, bookings and messages. [See the code](https://github.com/Mohamed-Hmidouch/AgencyVa)

<br>

**What I work with:** Java, Spring Boot, PostgreSQL, RabbitMQ, Python, Angular, Next.js, Docker

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tangier-dark.svg">
  <img src="assets/tangier-light.svg" width="100%" alt="Mohamed Hmidouch again, with the Cap Spartel lighthouse of Tangier as the letter I, between the Atlantic and the Mediterranean">
</picture>
