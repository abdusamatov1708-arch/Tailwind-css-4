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
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{html,js}", "./*.html"],
  theme: {
    extend: {
      // 1. Custom Brand Ranglari
      colors: {
        brand: {
          primary: '#4F46E5',   // Asosiy rang
          secondary: '#10B981', // Ikkinchi darajali rang
          accent: '#F59E0B',    // Urg'u rangi
        },
      },
      // 2. Custom Shrift O'lchamlari
      fontSize: {
        'display': ['2.5rem', { lineHeight: '1.2', fontWeight: '700' }],
        'caption': ['0.75rem', { lineHeight: '1.4', letterSpacing: '0.05em' }],
      },
    },
  },
  plugins: [],
}
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  /* Komponentlar uchun umumiy tayanch klass */
  .btn {
    @apply inline-flex items-center justify-center px-5 py-2.5 rounded-xl font-medium text-sm transition-all duration-300 focus:outline-none focus:ring-4 disabled:opacity-50 disabled:cursor-not-allowed;
  }

  /* 1. Primary Tugma */
  .btn-primary {
    @apply btn bg-brand-primary text-white hover:bg-indigo-700 active:scale-95 focus:ring-indigo-300;
  }

  /* 2. Secondary Tugma */
  .btn-secondary {
    @apply btn bg-brand-secondary text-white hover:bg-emerald-600 active:scale-95 focus:ring-emerald-300;
  }

  /* 3. Outline Tugma */
  .btn-outline {
    @apply btn border-2 border-brand-primary text-brand-primary hover:bg-brand-primary hover:text-white active:scale-95 focus:ring-indigo-200;
  }

  /* 4. Card Komponenti */
  .card {
    @apply bg-white p-6 rounded-2xl border border-gray-100 shadow-md hover:shadow-xl hover:-translate-y-1 transition-all duration-300;
  }

  /* 5. Input Komponenti */
  .input {
    @apply w-full px-4 py-2.5 rounded-xl border border-gray-300 bg-gray-50 text-gray-800 placeholder-gray-400 transition-all duration-300 hover:border-gray-400 focus:bg-white focus:border-brand-primary focus:ring-4 focus:ring-indigo-100 focus:outline-none;
  }
}
