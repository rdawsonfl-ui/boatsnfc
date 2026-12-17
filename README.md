# BoatsNFC

Tap-stand lead capture for boat shows and boat dealer lots. A clone of RVNFC (itself a clone of LeadsNFC), kept boat-only.
Single-file app (index.html) on Vercel. Data: shares the LeadsNFC backend (CarsNFC Supabase
project, tables prefixed `leads_`, schema in docs/). Stand links: `/?s=TOKEN` (`&preview=1` = no saves).
Industry dropdown picks the "Boats" row in `leads_industries`. Internal columns still named `rv_*` (year/make/model/model #/type) so the backend stays shared.
