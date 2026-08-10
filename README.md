# Tailwind-css-4
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{html,js}"],
  theme: {
    extend: {
      // 1. Custom Brand Ranglari
      colors: {
        brand: {
          primary: '#4F46E5',   // Asosiy binafsha/ko'k
          secondary: '#10B981', // Yashil
          accent: '#F59E0B',    // Sariq/Olovrang
        },
      },
      // 2. Custom Shrift O'lchamlari
      fontSize: {
        'display': ['2.5rem', { lineHeight: '1.2', fontWeight: '700' }], // Katta sarlavhalar uchun
        'caption': ['0.75rem', { lineHeight: '1.4', letterSpacing: '0.05em' }], // Kichik matnlar uchun
      },
    },
  },
  plugins: [],
}
