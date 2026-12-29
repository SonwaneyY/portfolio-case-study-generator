22 apr

tokens v1 shipped to booking + billing. 23 greys -> 6.

argument about naming. priyanka wants semantic names (surface-raised, text-muted). two team leads want literal (grey-200) because "we can read it".
ari: literal names is how we got 23 greys. went with semantic + a lookup page that shows the literal value. leads ok with that after seeing the lookup page

dark mode: customs team asked for it. ari said no for v1: doubles the QA surface, nobody has budget. logged as v2. customs lead not happy

components: what to do about Angular apps?
option A rewrite booking + tracking UI in new components (jonas estimate: 5 months, 2 teams)
option B web components wrapper so the Angular 12 apps can use the new ones without rewrite
option C leave angular apps on tokens only
DECISION: B. ari + priyanka prototype date picker as web component first since its the worst offender (9 of them)
