# .charos.com
try:
            with FAYL_NOMI.open("r", encoding="utf-8") as fayl:
                data = json.load(fayl)
        except FileNotFoundError:
            print("Saqlangan fayl topilmadi!")
            return
        except (OSError, json.JSONDecodeError) as xato:
            print(f"Faylni o'qishda xatolik: {xato}")
            return

        if not isinstance(data, list):
            print("Fayl formati noto'g'ri: ekinlar ro'yxati kutilgan edi.")
            return

        try:
            yangi_ekinlar = [Ekin.malumotdan_yarat(item) for item in data]
        except (KeyError, ValueError) as xato:
            print(f"Fayldagi ma'lumot noto'g'ri: {xato}")
            return

        self.ekinlar = yangi_ekinlar
        print("Ma'lumotlar fayldan yuklandi!")


ferma = FermerXojaligi("Baraka fermer xo'jaligi")

while True:
    print("\n===== FERMER XO'JALIGI =====")
    print("1. Ekin qo'shish")
    print("2. Ekinlar ro'yxati")
    print("3. Hisobot")
    print("4. Faylga saqlash")
    print("5. Fayldan yuklash")
    print("0. Chiqish")

    tanlov = input("Tanlovingiz: ").strip()

    if tanlov == "1":
        nomi = input("Ekin nomi: ").strip()
        if not nomi:
            print("Ekin nomi bo'sh bo'lmasligi kerak.")
            continue

        ekin = Ekin(
            nomi,
            son_kirit("Maydon (gektar): "),
            son_kirit("Hosildorlik (kg/ga): "),
            son_kirit("Xarajat (so'm): ", nolga_ruxsat=True),
            son_kirit("1 kg narxi (so'm): "),
        )
        ferma.ekin_qosh(ekin)

    elif tanlov == "2":
        ferma.royxat()

    elif tanlov == "3":
        ferma.hisobot()

    elif tanlov == "4":
        ferma.faylga_saqlash()

    elif tanlov == "5":
        ferma.fayldan_oqish()

    elif tanlov == "0":
        print("Dastur tugatildi!")
        break

    else:
        print("Noto'g'ri tanlov!")
