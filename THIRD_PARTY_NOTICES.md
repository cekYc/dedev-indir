# Üçüncü taraf yazılımlar

Dedev'in kendi kodu [MIT lisansıyla](LICENSE) dağıtılır. `Dedev.exe` ayrıca aşağıdaki
yazılımları içerir; her biri kendi lisansına tabidir.

## pystray (LGPLv3)

Sistem tepsisi simgesi için [pystray](https://github.com/moses-palmer/pystray) kullanılır.
Telif hakkı Moses Palmér'e aittir ve GNU Lesser General Public License, sürüm 3 (LGPLv3) ile
lisanslanmıştır. Dedev pystray'i değiştirmeden kullanır.

- Lisans metinleri: [LGPLv3](licenses/pystray/COPYING.LGPL), [GPLv3](licenses/pystray/COPYING)
- pystray'in kaynak kodu: <https://github.com/moses-palmer/pystray>
- pystray'i kendi değiştirdiğin bir sürümle kullanabilirsin: `requirements.txt` içindeki
  pystray satırını değiştirip Dedev'i `build_windows.bat` ile yeniden derlemek yeterlidir.

## Diğerleri

| Yazılım | Lisans |
|---|---|
| [Python](https://docs.python.org/3/license.html) | PSF License |
| [Tcl/Tk](https://www.tcl-lang.org/software/tcltk/license.html) | Tcl/Tk License |
| [cryptography](https://github.com/pyca/cryptography) | Apache-2.0 veya BSD-3-Clause |
| [Pillow](https://github.com/python-pillow/Pillow) | MIT-CMU |
| [cffi](https://github.com/python-cffi/cffi) | MIT-0 |
| [pycparser](https://github.com/eliben/pycparser) | BSD-3-Clause |
| [six](https://github.com/benjaminp/six) | MIT |
| [PyInstaller](https://github.com/pyinstaller/pyinstaller) (önyükleyici) | GPLv2, dağıtım istisnasıyla |
