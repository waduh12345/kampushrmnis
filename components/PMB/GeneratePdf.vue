<!-- pages/index.vue -->
<template>
  <div>
    <div id="content-to-convert">
      <!-- Your HTML content here -->
      <h1>Hello, World!</h1>
      <p>This is a sample content to be converted to PDF.</p>
    </div>
    <button @click="generateRegistrationFormPDF">Convert to PDF</button>
  </div>
</template>

<script setup>
import { jsPDF } from 'jspdf';
import headerletter from '@/assets/images/headerletter.png';
const form = ref(null);
const kip = ref('');
const kks = ref('');
const nik = ref('');
const name = ref('');
const place_of_birth = ref('');
const birth_date = ref('');
const gender = ref('');
const religion = ref('');
const entrance_date = ref('2024-09-09');
const email = ref('');
const phone_1 = ref('');
const phone_2 = ref('');
const province_id = ref('');
const city_id = ref('');
const district_id = ref('');
const subdistrict_id = ref('');
const post_code = ref('');
const address = ref('');
const anak_ke = ref('');
const dari_jumlah_anak = ref('');
const nama_ayah = ref('');
const nama_ibu = ref('');
const pekerjaan_ayah = ref('');
const pekerjaan_ibu = ref('');
const nik_ayah = ref('');
const nik_ibu = ref('');
const no_kk = ref('');
const asal_sekolah = ref('');
const tripay_method = ref('BRIVA');
const nisn = ref('');

const requiredRules = [(v) => !!v || 'This field is required'];
const emailRules = [
  (v) => !!v || 'E-mail is required',
  (v) => /.+@.+\..+/.test(v) || 'E-mail must be valid',
];
const nikRules = [
  (v) => !!v || 'This field is required',
  (v) => (v && v.toString().length === 16) || 'NIK/KK must be 16 digits',
];

const religions = [
  'Islam',
  'Katolik',
  'Protestan',
  'Hindu',
  'Budha',
  'Konghucu',
];
const tripayMethods = [
  'PERMATAVA',
  'BNIVA',
  'BRIVA',
  'MANDIRIVA',
  'MUAMALATVA',
  'CIMBVA',
  'OCBCVA',
  'DANAMONVA',
  'OTHERBANKVA',
  'ALFAMART',
  'INDOMARET',
  'ALFAMIDI',
  'OVO',
  'QRIS',
  'QRISC',
  'QRIS2',
  'DANA',
  'SHOPEEPAY',
  'QRIS_SHOPEEPAY',
];

const provinces = ref([
  { id: '11', text: 'Aceh' },
  { id: '12', text: 'Sumatera Utara' },
]);

const cities = ref([
  { id: '1101', text: 'Banda Aceh' },
  { id: '1102', text: 'Savu-Lempeng' },
]);

const districts = ref([
  { id: '110101', text: 'Kuta Alam' },
  { id: '110102', text: 'Kuta Raja' },
]);

const subdistricts = ref([
  { id: '1101012001', text: 'Kuta Barat' },
  { id: '1101012002', text: 'Kuta Timur' },
]);
const generateRegistrationFormPDF = () => {
  // Create a new jsPDF instance with A4 size
  const doc = new jsPDF({
    orientation: 'portrait',
    unit: 'mm',
    format: 'a4',
  });

  const img = new Image();
  img.src = headerletter;

  img.onload = () => {
    const imgWidth = 210;
    const imgHeight = (img.height * imgWidth) / img.width;
    doc.addImage(img, 'PNG', 0, 0, imgWidth, imgHeight);
    let startingY = imgHeight - 20;
    // Add date line
    doc.setFontSize(12);
    doc.setFont('helvetica', 'normal');
    doc.setTextColor(0, 0, 0);
    const today = new Date();
    const dateString = `${today.getDate().toString().padStart(2, '0')}/${(
      today.getMonth() + 1
    )
      .toString()
      .padStart(2, '0')}/${today.getFullYear()}`;
    const registrationNumber = 'No : 727272772727272'; // Example registration number

    const regWidth = doc.getTextWidth(registrationNumber);

    // Calculate positions
    const margin = 10;
    const availableWidth = 210 - 2 * margin; // A4 width - margins
    const dateX = margin;
    const regX = availableWidth - regWidth + margin;

    // Add date and registration number
    doc.setFontSize(12);
    doc.setFont('helvetica', 'normal');
    doc.setTextColor(0, 0, 0);
    doc.text(`Tanggal: ${dateString}`, dateX, startingY + 30);
    doc.text(registrationNumber, regX, startingY + 30);

    startingY -= 10;
    // Add sections
    const sections = [
      { title: 'INFORMASI PRIBADI', y: startingY + 50 },
      { title: 'INFORMASI KONTAK', y: startingY + 100 },
    ];

    sections.forEach((section) => {
      doc.setFontSize(14);
      doc.setFont('helvetica', 'bold');
      doc.setTextColor(255, 140, 0);
      doc.text(section.title, 10, section.y);
      doc.setDrawColor(255, 140, 0);
      doc.line(10, section.y + 2, 200, section.y + 2);
    });

    const getProvince = provinces.value.find(
      (province) => province.id === province_id.value
    );
    const getCity = cities.value.find((city) => city.id === city_id.value);
    const getDistrict = districts.value.find(
      (district) => district.id === district_id.value
    );
    const getSubdistrict = subdistricts.value.find(
      (subdistrict) => subdistrict.id === subdistrict_id.value
    );

    // Add filled data
    const fields = [
      { label: 'Nama', value: name.value, x: 10, y: startingY + 60 },
      {
        label: 'Gender',
        value: gender.value === 'L' ? 'Laki-laki' : 'Perempuan',
        x: 10,
        y: startingY + 70,
      },
      {
        label: 'Agama',
        value: religion.value,
        x: 110,
        y: startingY + 70,
      },
      {
        label: 'Tanggal Lahir',
        value: birth_date.value,
        x: 10,
        y: startingY + 80,
      },
      {
        label: 'Tempat Lahir',
        value: place_of_birth.value,
        x: 110,
        y: startingY + 80,
      },
      {
        label: 'Nama Ayah',
        value: nama_ayah.value,
        x: 10,
        y: startingY + 90,
      },
      {
        label: 'Nama Ibu',
        value: nama_ibu.value,
        x: 110,
        y: startingY + 90,
      },
      { label: 'Alamat', value: address.value, x: 10, y: startingY + 110 },

      {
        label: 'Provinsi',
        value: getProvince ? getProvince.text : '-',
        x: 10,
        y: startingY + 120,
      },
      {
        label: 'Kota/Kabupaten',
        value: getCity ? getCity.text : '-',
        x: 110,
        y: startingY + 120,
      },
      {
        label: 'Kecamatan',
        value: getDistrict ? getDistrict.text : '-',
        x: 10,
        y: startingY + 130,
      },
      {
        label: 'Desa/Kelurahan',
        value: getSubdistrict ? getSubdistrict.text : '-',
        x: 110,
        y: startingY + 130,
      },
      { label: 'Kode Pos', value: post_code.value, x: 10, y: startingY + 140 },
      {
        label: 'Email',
        value: email.value || '-',
        x: 110,
        y: startingY + 140,
      },
      {
        label: 'Telepon 1',
        value: phone_1.value || '-',
        x: 10,
        y: startingY + 150,
      },
      {
        label: 'Telepon 2',
        value: phone_2.value || '-',
        x: 110,
        y: startingY + 150,
      },
      // {
      //   label: 'Service Name',
      //   value: 'Service Example',
      //   x: 10,
      //   y: startingY + 160,
      // },
      // { label: 'Payment Detail', value: 'Cash', x: 10, y: startingY + 170 },
      // { label: 'Comments', value: 'No comments', x: 10, y: startingY + 180 },
    ];

    doc.setFontSize(12);
    doc.setFont('helvetica', 'normal');
    doc.setTextColor(0, 0, 0);

    fields.forEach((field) => {
      doc.text(`${field.label}: ${field.value}`, field.x, field.y);
    });

    doc.save(`Registrasi PMB - ${name.value}.pdf`);
    resetForm();
  };

  img.onerror = () => {
    console.error('Failed to load image.');
  };
};
</script>
