# SharpSkates – hokejová škola

Webová aplikácia na rezervácie tréningov, platby QR kódom, storno poplatky a feedback.

## Odkazy (po zverejnení)

- Tréner (admin): `https://VASA-ADRESA/#admin`
- Klienti (hráči a rodičia): `https://VASA-ADRESA/#klient`

Odkazy si aplikácia poskladá sama. Nájdete ich aj v appke v časti **Nastavenia → Odkazy na aplikáciu**.

## Zverejnenie – rýchla cesta (Netlify, z počítača)

1. Rozbaľte tento ZIP do priečinka.
2. Otvorte https://app.netlify.com/drop a pretiahnite naň celý priečinok.
3. Založte si bezplatný účet a stránku si prevezmite (claim), inak sa zmaže.
4. V Netlify: **Site configuration → Change site name** a zvoľte napr. `sharpskates` (adresa bude `sharpskates.netlify.app`).
5. Aktualizácia: v Netlify otvorte stránku → **Deploys** a pretiahnite nový priečinok. Adresa zostane rovnaká.

## Zverejnenie – s automatickými aktualizáciami (GitHub)

1. Založte si účet na https://github.com a nový repozitár `sharpskates` (Public alebo Private).
2. V repozitári: **Add file → Upload files** a nahrajte všetky súbory z tohto ZIP-u (nie samotný ZIP).
3. Na https://app.netlify.com (alebo https://vercel.com) zvoľte **Add new site / project → Import from GitHub** a vyberte repozitár. Nastavenia buildu nechajte prázdne (žiadny build príkaz, publikovaný priečinok = koreň).
4. Každá nová verzia nahraná do repozitára sa zverejní automaticky na tej istej adrese.

## Prihlásenie

1. **Najprv tréner:** otvorte odkaz s `#admin` a vytvorte účet trénera. Dostanete **záchranný kód** – uložte si ho, iba s ním obnovíte zabudnuté heslo trénera.
2. **Rodičia:** otvoria odkaz s `#klient`, v záložke **Registrácia** si vytvoria účet a pridajú svojho hráča. Rodič vidí iba svojich hráčov.
3. **Zabudnuté heslo rodiča:** tréner v **Nastavenia → Účty rodičov** vytvorí dočasné heslo; rodič si ho po prihlásení zmení.
4. **PIN:** v profile (ikona s iniciálami vpravo hore) si každý môže zapnúť 4-miestny PIN na rýchle odomknutie.

## Ikona na ploche

- iPhone: otvorte odkaz v **Safari → Zdieľať → Pridať na plochu**.
- Android: otvorte odkaz v **Chrome → Menu ⋮ → Pridať na plochu / Inštalovať aplikáciu**.

Ikona používa súbory `apple-touch-icon.png`, `icon-192.png` a `logo.png`.

## Súbory

| Súbor | Účel |
|---|---|
| index.html | celá aplikácia |
| logo.png | logo 512 × 512 (Android, manifest) |
| icon-192.png | ikona 192 × 192 (Android) |
| apple-touch-icon.png | ikona 180 × 180 (iPhone) |
| favicon-32.png | ikona v prehliadači |
| manifest.json | inštalácia pre klientov (otvára `#klient`) |
| manifest-admin.json | inštalácia pre trénera (otvára `#admin`) |

## Dôležité

Dáta (hráči, tréningy, platby, feedback) sa zatiaľ ukladajú iba v prehliadači daného zariadenia. Pre zdieľanie medzi trénerom a rodičmi treba doplniť spoločnú databázu. Rovnako účty: rodič, ktorý sa zaregistruje na svojom telefóne, existuje zatiaľ iba na tom telefóne – skutočné spoločné účty prinesie až databáza s prihlasovaním (napr. Supabase).
