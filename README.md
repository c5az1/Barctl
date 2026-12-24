# Barctl

Barctl adalah aplikasi kontroler media (*now-playing bar*) ringan untuk desktop dan taskbar Windows, dibangun dengan C++ Win32 dan Direct2D. Barctl memakai sesi media sistem Windows tanpa akun, API key, hook, atau injeksi DLL.

## Fitur Utama

- **Kontrol media sistem** melalui Windows SMTC: Play/Pause, Next, Previous, serta volume player dengan mouse wheel.
- **Mode overlay mengambang** dan mode **"In the taskbar"** yang menempatkan bar di ruang kosong taskbar.
- **Tooltip mengambang** yang menampilkan judul lagu dan artis saat kursor diarahkan ke bar pada mode taskbar.

## Cara Build

- **GitHub Actions (manual):** buka tab **Actions** → pilih workflow `build` → klik **Run workflow** (`workflow_dispatch`). Artefak `Barctl-windows` berisi `Barctl.exe`.
- **Lokal (Windows):** dengan CMake dan MSVC (atau toolchain portable di `tools\`):

  ```powershell
  .\build.ps1
  ```

Alternatifnya: `cmake --preset ci` lalu `cmake --build --preset ci --config Release`. Hasil build ada di `dist\Barctl.exe`.

## Credits

Proyek ini merupakan fork dan modifikasi dari proyek asli [minibar-now-playing-overlay](https://github.com/AceisX/minibar-now-playing-overlay) oleh [AceisX](https://github.com/AceisX) (https://github.com). Hak cipta asli tetap dipertahankan sesuai ketentuan lisensi.

## License

MIT — lihat [LICENSE](LICENSE).
