# PotaTube - Progres

## Fase 1a: identitas (menunggu hasil build)
- `app/build.gradle.kts`: applicationId `com.potatube.app`, nama `PotaTube` / `PotaTube Debug`.
- `.github/workflows/ci.yml`: APK debug diunggah tanpa kunci tanda tangan, rilis nightly dimatikan.
- Background Play (`pause_screen_off=false`) dan PiP sudah aktif bawaan, tidak diubah.
- Extractor dan `namespace` tidak diubah.

## Fase 1b (belum)
- [ ] Desain dari DynaLock-app_2
- [ ] Kapsul Liquid Glass: Beranda, Shorts, Pengguna

## Fase 2: login server (belum)
- Daftarkan `com.potatube.app` dan `com.potatube.app.debug` di Firebase, taruh `google-services.json` di `app/`, aktifkan Auth Email/Password dan Firestore.

## Fase 3: Shorts (belum)
- ViewPager2 vertikal + ExoPlayer.
