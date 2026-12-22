# Correctif micro USB / « Hey Google » pour Android sur Raspberry Pi 5

Patch source de l'APEX audio, service de routage USB et paquets TWRP (installation, retour arrière),
valables pour une seule build : KonstaKANG LineageOS 23.2 / Android 16 du 20 mai 2026. Le dépôt est
public : aucune adresse, aucun nom de machine ni numéro de série dans les fichiers ou les exemples
(écrire `SERIAL`, `IP:PORT`).

## Commandes

Contrôles sans appareil, repris de `.github/workflows/validate.yml` :

```sh
for f in apply-usb-mic-runtime.sh scripts/build-release.sh \
  recovery/{install,rollback}/META-INF/com/google/android/update-binary; do bash -n "$f"; done
git apply --numstat patches/0002-audio-alsa-read-input-synchronously.patch   # un seul fichier : StreamAlsa.cpp
grep -R -E 'pkill|am force-stop' recovery scripts diagnostics/audio-policy   # ne doit rien trouver
```

Helper de routage, puis ZIP de release :

```sh
(cd diagnostics/speech-test && gradle :app:assembleDebug --no-daemon)
APEX_PATH=/chemin/com.android.hardware.audio.rpi.apex \
ROUTE_APK_PATH=diagnostics/speech-test/app/build/outputs/apk/debug/app-debug.apk \
  ./scripts/build-release.sh
```

- Pas de wrapper Gradle ; le plugin Android 8.9.1 demande Gradle 8.11.1 ou plus et Java 17.
- L'APEX corrigé n'est pas dans le dépôt et se compile dans un arbre AOSP (`docs/BUILD-FR.md`). Sans lui,
  `scripts/build-release.sh` s'arrête. Ce script efface `DIST_DIR` (`dist/` par défaut) avant d'écrire.

## Pièges

- Les deux `update-binary` tournent sous TWRP (`/sbin/sh`) et `diagnostics/audio-policy/usb-mic-runtime.sh`
  sous Android (`/system/bin/sh`) : shell POSIX, fins de ligne LF. `bash -n` laisse passer les bashismes.
- Les marqueurs `@…_SHA256@` des `update-binary` sont remplis par `scripts/build-release.sh` : seuls les ZIP
  qu'il produit sont installables.
- L'installateur et le rollback n'acceptent que des empreintes connues. Avant de publier un `.rc`, un script ou
  un helper modifié, garder dans les listes `PREVIOUS_*` des deux `update-binary` l'empreinte de chaque version
  déjà diffusée ; sinon les appareils déjà équipés sont refusés. Pour l'APEX, seuls le stock et la version
  corrigée courante passent.
- Un nouvel APEX impose de changer `validated_apex_sha` dans `scripts/build-release.sh` et les empreintes citées
  dans la documentation (`git grep 1781c9c0`). Un patch modifié change aussi celle de `docs/PROVENANCE-FR.md`.
- Le gain du micro reste à 20/30 : à 30, les phrases longues de l'enrôlement Voice Match saturent. Il est
  réglé à deux endroits, `apply-usb-mic-runtime.sh` et `diagnostics/audio-policy/usb-mic-runtime.sh`.
- `apply-usb-mic-runtime.sh` prend le premier appareil ADB venu si on ne lui donne pas de numéro de série. Ne pas le
  lancer avant les contrôles d'après redémarrage : il masquerait un défaut de persistance.
- Pistes déjà écartées : `ro.audio.usb.period_us=20000` ne supprime pas la course, et le correctif ne touche à
  aucun XML d'Audio Policy.

## Interdits

- Ne pas contourner ni élargir les gardes SHA-256 pour une autre build : une révision ou une signature différente
  impose de recompiler et signer un APEX pour la build cible.
- Pas de flash ni d'écriture dans `/vendor` sans sauvegarde TWRP vérifiée de `/vendor` et ZIP de rollback
  sous la main. Le rollback dépend d'une copie de l'APEX stock dans `/data` ; si elle est perdue, il ne reste que
  la sauvegarde TWRP ou l'OTA officiel exact.
- Pendant l'enrôlement Voice Match, n'arrêter que l'unique processus isolé `u0_i*` / `gsa.hot`. Jamais de `pkill`
  ni de `:interactor` ; s'il y a zéro ou plusieurs candidats, s'arrêter (`docs/VOICE-MATCH-FR.md`).
- Ne jamais ajouter au dépôt ni à une release : APEX stock, image Android, GApps, Widevine, sauvegarde,
  enregistrement vocal, clé de signature. KonstaKANG interdit les miroirs de ses builds.
- Ne pas présenter le paquet comme officiel ni universel.

## Où lire

- Installer, vérifier après redémarrage, revenir en arrière : `docs/TUTORIEL-FR.md`
- Commits, signatures et mesures sur matériel : `docs/PROVENANCE-FR.md`
- État du paquet publié et ce qui reste à tester : `RELEASE-NOTES.md`
