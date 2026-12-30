NILWELLA BOAT SIMULATOR — PLAYABLE WEB MVP

මෙය browser එකෙන් ධාවනය කළ හැකි 3D MVP project එකකි.

පරිගණකයේ ධාවනය:
1. ZIP එක extract කරන්න.
2. Project folder එක තුළ Terminal / CMD open කරන්න.
3. python -m http.server 8000 ලෙස run කරන්න.
4. Chrome එකෙන් http://localhost:8000 open කරන්න.

Online publish:
index.html එක HTTPS static hosting සේවාවකට upload කළ යුතුය. Public link එකක් මේ ZIP එකෙන් ස්වයංක්‍රීයව ලැබෙන්නේ නැත.

Controls:
W/S = ඉදිරියට/පසුපසට, A/D = හැරවීම, C = camera, N = day/night.
Phone එකේ තිරයේ buttons භාවිතා කරන්න.

Mission:
වරායෙන් පිටවී fishing zone එකට යන්න, මසුන් 5ක් අල්ලා නැවත වරායට එන්න. වරාය අසලදී Refuel/Reset භාවිතා කරන්න.

සීමාවන්:
- මෙය playable MVP/prototype එකක් මිස commercial finished game එකක් නොවේ.
- Nilwella වෙරළ සහ වරාය තවම approximate scene එකකි; නිවැරදි surveyed map එකක් නොවේ.
- Online player connection එක PeerJS peer-to-peer demo එකක් පමණි; production multiplayer server, accounts, persistence, moderation, anti-cheat ඇතුළත් නොවේ.
- 3D model සහ ocean visuals procedural placeholders ය; photorealistic AAA assets නොවේ.
- Three.js සහ PeerJS සඳහා internet/CDN අවශ්‍ය වේ.
