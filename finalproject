# Deadline Tracker

class Task:
    def __init__(self, judul, matkul, deadline):
        self.judul = judul
        self.matkul = matkul
        self.deadline = deadline
        self.__selesai = False

    def tandai_selesai(self):
        self.__selesai = True

    def sudah_selesai(self):
        return self.__selesai

    def jenis(self):
        return "Individu"

    def tampilkan(self):
        if self.__selesai:
            status = "Selesai"
        else:
            status = "Belum selesai"

        print("   Judul       :", self.judul)
        print("   Mata kuliah :", self.matkul)
        print("   Deadline    :", self.deadline)
        print("   Jenis       :", self.jenis())
        print("   Status      :", status)

class TugasKelompok(Task):
    def __init__(self, judul, matkul, deadline, anggota):
        super().__init__(judul, matkul, deadline)
        self.anggota = anggota
        self.pembagian = {}

    def jenis(self):
        return "Kelompok"

    def bagi_tugas(self, nama, bagian):
        self.pembagian[nama] = bagian

    def tampilkan(self):
        super().tampilkan()
        print("   Anggota     :", ", ".join(self.anggota))

        if len(self.pembagian) == 0:
            print("   Pembagian   : belum dibagi")
        else:
            print("   Pembagian   :")
            for nama in self.anggota:
                if nama in self.pembagian:
                    print("      -", nama, ":", self.pembagian[nama])
                else:
                    print("      -", nama, ": (belum dapat bagian)")


def input_wajib(pesan):
    while True:
        teks = input(pesan).strip()
        if teks != "":
            return teks
        print("Input tidak boleh kosong, coba lagi.")


def pilih_nomor(daftar):
    try:
        nomor = int(input("Masukkan nomor tugas: "))
        if nomor >= 1 and nomor <= len(daftar):
            return nomor - 1
        print("Nomor tidak ada di daftar.")
    except ValueError:
        print("Harus memasukkan angka!")
    return -1


def tampilkan_singkat(daftar):
    nomor = 1
    for tugas in daftar:
        print(nomor, ".", tugas.judul, "-", tugas.matkul, "(" + tugas.jenis() + ")")
        nomor = nomor + 1


def lihat_tugas(daftar):
    print("\n--- DAFTAR TUGAS ---")
    if len(daftar) == 0:
        print("Belum ada tugas.")
        return

    nomor = 1
    for tugas in daftar:
        print("\nTugas", nomor)
        tugas.tampilkan()
        nomor = nomor + 1


def tambah_tugas(daftar):
    print("\n--- TAMBAH TUGAS ---")
    judul = input_wajib("Judul tugas  : ")
    matkul = input_wajib("Mata kuliah  : ")
    deadline = input_wajib("Deadline (contoh 2026-12-20): ")
    jenis = input("Tugas kelompok? (y/n): ").lower()

    if jenis == "y":
        teks_anggota = input_wajib("Nama anggota (pisahkan dengan koma): ")
        anggota = []
        for nama in teks_anggota.split(","):
            nama = nama.strip()
            if nama != "":
                anggota.append(nama)
        tugas = TugasKelompok(judul, matkul, deadline, anggota)
    else:
        tugas = Task(judul, matkul, deadline)

    daftar.append(tugas)
    print("Tugas berhasil ditambahkan!")


def cari_tugas(daftar):
    print("\n--- CARI TUGAS ---")
    if len(daftar) == 0:
        print("Belum ada tugas.")
        return

    kata = input_wajib("Masukkan kata kunci: ").lower()
    jumlah_ketemu = 0

    for tugas in daftar:
        if kata in tugas.judul.lower() or kata in tugas.matkul.lower():
            print()
            tugas.tampilkan()
            jumlah_ketemu = jumlah_ketemu + 1

    if jumlah_ketemu == 0:
        print("Tugas tidak ditemukan.")
    else:
        print("\nDitemukan", jumlah_ketemu, "tugas.")


def tandai_selesai(daftar):
    print("\n--- TANDAI TUGAS SELESAI ---")
    if len(daftar) == 0:
        print("Belum ada tugas.")
        return

    tampilkan_singkat(daftar)
    index = pilih_nomor(daftar)

    if index != -1:
        tugas = daftar[index]
        if tugas.sudah_selesai():
            print("Tugas ini sudah selesai sebelumnya.")
        else:
            tugas.tandai_selesai()
            print("Tugas '" + tugas.judul + "' ditandai selesai!")


def bagi_tugas_kelompok(daftar):
    print("\n--- BAGI TUGAS KELOMPOK ---")
    daftar_kelompok = []
    for tugas in daftar:
        if isinstance(tugas, TugasKelompok):
            daftar_kelompok.append(tugas)

    if len(daftar_kelompok) == 0:
        print("Belum ada tugas kelompok. Fitur ini hanya untuk tugas kelompok.")
        return

    tampilkan_singkat(daftar_kelompok)
    index = pilih_nomor(daftar_kelompok)
    if index == -1:
        return

    tugas = daftar_kelompok[index]
    print("\nBagi tugas untuk:", tugas.judul)
    print("Kosongkan lalu tekan Enter untuk melewati anggota.")

    for nama in tugas.anggota:
        bagian = input("Bagian untuk " + nama + ": ").strip()
        if bagian != "":
            tugas.bagi_tugas(nama, bagian)

    print("\nPembagian tugas tersimpan!")
    tugas.tampilkan()


def hapus_tugas(daftar):
    print("\n--- HAPUS TUGAS ---")
    if len(daftar) == 0:
        print("Belum ada tugas.")
        return

    tampilkan_singkat(daftar)
    index = pilih_nomor(daftar)

    if index != -1:
        yakin = input("Yakin hapus '" + daftar[index].judul + "'? (y/n): ").lower()
        if yakin == "y":
            daftar.pop(index)
            print("Tugas berhasil dihapus.")
        else:
            print("Batal menghapus.")


daftar_tugas = []

while True:
    print("\n========== DEADLINE TRACKER ==========")
    print("1. Lihat semua tugas")
    print("2. Tambah tugas")
    print("3. Cari tugas")
    print("4. Tandai tugas selesai")
    print("5. Bagi tugas (khusus kelompok)")
    print("6. Hapus tugas")
    print("7. Keluar")
    pilihan = input("Pilih menu: ")

    if pilihan == "1":
        lihat_tugas(daftar_tugas)
    elif pilihan == "2":
        tambah_tugas(daftar_tugas)
    elif pilihan == "3":
        cari_tugas(daftar_tugas)
    elif pilihan == "4":
        tandai_selesai(daftar_tugas)
    elif pilihan == "5":
        bagi_tugas_kelompok(daftar_tugas)
    elif pilihan == "6":
        hapus_tugas(daftar_tugas)
    elif pilihan == "7":
        break
    else:
        print("Menu tidak ada.")
