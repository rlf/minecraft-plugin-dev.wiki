# Introduktion

Dette projekt er et forsøg på at få oversat nogle basale vejledninger fra Engelsk til Dansk - så vi kan tilbyde et "Minecraft Mod Udviklingsforløb" i Coding Pirates - Århus.

# Hvad er Minecraft Mods?
Ordet [Mods](http://minecraft.gamepedia.com/Mods) er bare en kort måde at sige "Modifications" på, der er det engelske ord for "ændringer".

Altså udtrykker Mods fællesbetegnelsen for måder man har valgt at ændre på den udgave af Minecraft, som Mojang har udgivet.

Mods kommer i flere forskellige udgaver, men fælles for dem alle er, at de faktisk går ind og ændrer på den software som Mojang i princippet har Copyright på. Det betyder, at der har været en del uro forbundet med "modding", der har indvirkning på, hvor besværligt det er både at udvikle og opdatere moddede udgaver af Minecraft.
# Mod Platforme
## MCP
MCP står for "Mod Coder Pack", og er oprindeligt et tiltag til, at bygge bro imellem mods og Minecraft ved at reverse-engineer primære klasser og funktioner fra Minecraft, og stille dem til rådighed i et API.
## Forge
Forge er baseret på MCP, og tilbyder både klient-side og server-side modifikationer. Kendte Forge Mods inkluderer Feed The Beast (FTB), Ozone, Skyworlds og Tekkit.

Fælles for Forge Mod Packs er, at de er meget omfattende, dvs. ændrer på mange aspekter af spil-oplevelsen. Det betyder, at der er mange afhængigheder, der gør, at de ofte er flere versioner bagud. Tekkit fungerer f.eks. kun til Minecraft 1.6.4.
## Bukkit
Bukkit er et API der er udviklet til server-plugin udvikling, og helt klart den mest udbredte form for Minecraft servere der er i brug. Der findes et hav af forskellige servere der implementerer Bukkit. Den mest kendte er nok Spigot, der har overtaget udviklingen og vedligeholdelse af Bukkit og CraftBukkit efter [[Wolvereness Episoden]].
## Sponge
Efter [[Wolvereness Episoden]] gik en hel del af "de tunge drenge" fra Minecraft Modding Communitiet sammen, og startede Sponge. Sponge er baseret på Forge, men forsøger at introducere et "nyt og bedre API", der kan stå istedet for Bukkit.