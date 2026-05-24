# Tutorial Pembuatan Website Portofolio Barista Premium dengan Next.js, Shadcn/UI, Tailwind CSS, dan Genkit AI

Tutorial ini memandu Anda membuat website portofolio interaktif untuk seorang barista bernama **Alief**. Website ini memiliki desain modern dengan skema warna kopi yang hangat, antarmuka premium, serta fitur cerdas berbasis kecerdasan buatan (**Personal Statement AI Generator**) menggunakan Google Genkit dan model Gemini.

---

## Daftar Isi
1. [Prasyarat & Persiapan](#prasyarat--persiapan)
2. [Langkah 1: Inisiasi Proyek Next.js](#langkah-1-inisiasi-proyek-nextjs)
3. [Langkah 2: Instalasi Dependensi](#langkah-2-instalasi-dependensi)
4. [Langkah 3: Konfigurasi Shadcn/UI](#langkah-3-konfigurasi-shadcnui)
5. [Langkah 4: Konfigurasi Desain Sistem & Tema Kopi](#langkah-4-konfigurasi-desain-sistem--tema-kopi)
6. [Langkah 5: Penyusunan Data Portofolio](#langkah-5-penyusunan-data-portofolio)
7. [Langkah 6: Integrasi Genkit AI](#langkah-6-integrasi-genkit-ai)
8. [Langkah 7: Server Actions untuk Validasi & AI](#langkah-7-server-actions-untuk-validasi--ai)
9. [Langkah 8: Membuat Komponen UI Portofolio](#langkah-8-membuat-komponen-ui-portofolio)
10. [Langkah 9: Mengatur Halaman Utama & Layout](#langkah-9-mengatur-halaman-utama--layout)
11. [Langkah 10: Uji Coba & Menjalankan Proyek](#langkah-10-uji-coba--menjalankan-proyek)

---

## Prasyarat & Persiapan
Sebelum memulai, pastikan perangkat Anda telah terinstal:
* **Node.js** (versi 18.x atau yang lebih baru)
* **npm** atau **yarn**
* **Google Gemini API Key** (Dapatkan secara gratis melalui Google AI Studio)

---

## Langkah 1: Inisiasi Proyek Next.js
Jalankan perintah berikut di terminal Anda untuk menginisiasi proyek Next.js baru:

```bash
npx create-next-app@latest alief-kun
```

Pilih opsi konfigurasi berikut saat diminta:
* **Would you like to use TypeScript?** › Yes
* **Would you like to use ESLint?** › Yes
* **Would you like to use Tailwind CSS?** › Yes
* **Would you like to use `src/` directory?** › Yes
* **Would you like to use App Router? (recommended)** › Yes
* **Would you like to customize the default import alias (@/*)?** › Yes

Setelah proses inisiasi selesai, masuk ke direktori proyek Anda:
```bash
cd alief-kun
```

---

## Langkah 2: Instalasi Dependensi
Kita memerlukan beberapa library pendukung untuk menangani ikon, validasi form, Firebase (opsional), serta Google Genkit AI. Jalankan perintah instalasi berikut:

```bash
npm install lucide-react @hookform/resolvers react-hook-form zod firebase dotenv
npm install genkit @genkit-ai/google-genai @genkit-ai/next
npm install -D genkit-cli
```

---

## Langkah 3: Konfigurasi Shadcn/UI
Inisialisasi Shadcn/UI di dalam proyek dengan perintah berikut:

```bash
npx shadcn@latest init
```

Konfigurasikan preferensi sesuai kebutuhan Anda (disarankan menggunakan CSS Variables agar fleksibel dengan kustomisasi warna). Setelah diinisiasi, instal beberapa komponen UI Shadcn yang kita butuhkan:

```bash
npx shadcn@latest add button card progress input textarea label toast sheet badge dialog
```

Langkah ini akan membuat folder `src/components/ui/` yang berisi berkas kode komponen mentah yang siap kita gunakan dan kustomisasi.

---

## Langkah 4: Konfigurasi Desain Sistem & Tema Kopi
Untuk menciptakan nuansa kedai kopi yang hangat, kita akan menyesuaikan warna dasar Tailwind CSS dan variabel global CSS.

### 1. File: `src/app/globals.css`
Ganti isi berkas global CSS untuk mendefinisikan warna tema kopi (Warm Cream untuk light mode / Default, dan Dark Coffee Ground untuk dark mode):

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  font-family: Arial, Helvetica, sans-serif;
}

@layer base {
  :root {
    --background: 25 25% 15%; /* Dark Coffee Ground */
    --foreground: 35 40% 90%; /* Light Cream Text */
    --card: 25 25% 20%;
    --card-foreground: 35 40% 90%;
    --popover: 25 25% 20%;
    --popover-foreground: 35 40% 90%;
    --primary: 30 50% 75%; /* Lighter Brown for Dark Mode */
    --primary-foreground: 25 25% 10%;
    --secondary: 25 25% 25%;
    --secondary-foreground: 35 40% 90%;
    --muted: 25 25% 25%;
    --muted-foreground: 35 30% 70%;
    --accent: 25 60% 65%; /* Muted Orange for Dark Mode */
    --accent-foreground: 0 0% 100%;
    --destructive: 0 62.8% 50.6%;
    --destructive-foreground: 0 0% 98%;
    --border: 25 25% 30%;
    --input: 25 25% 30%;
    --ring: 30 50% 75%;
    --radius: 0.5rem;
  }
  .dark {
    --background: 35 52% 95%; /* Warm Cream */
    --foreground: 25 35% 25%; /* Dark Brown */
    --card: 35 40% 98%;
    --card-foreground: 25 35% 25%;
    --popover: 35 40% 98%;
    --popover-foreground: 25 35% 25%;
    --primary: 25 45% 40%; /* Medium Coffee Brown */
    --primary-foreground: 35 50% 95%;
    --secondary: 35 50% 90%; /* Light Latte */
    --secondary-foreground: 25 35% 25%;
    --muted: 35 50% 90%;
    --muted-foreground: 25 25% 55%;
    --accent: 20 70% 55%; /* Warm Orange Accent */
    --accent-foreground: 0 0% 100%;
    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 0 0% 98%;
    --border: 35 40% 88%;
    --input: 35 40% 91%;
    --ring: 25 45% 40%;
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground;
  }
  section {
    @apply w-full py-12 md:py-24 lg:py-32;
  }
}
```

### 2. File: `tailwind.config.ts`
Sesuaikan berkas konfigurasi Tailwind Anda untuk mendaftarkan variabel warna dan juga mendefinisikan font khusus:

```typescript
import type {Config} from 'tailwindcss';

export default {
  darkMode: ['class'],
  content: [
    './src/pages/**/*.{js,ts,jsx,tsx,mdx}',
    './src/components/**/*.{js,ts,jsx,tsx,mdx}',
    './src/app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      fontFamily: {
        body: ['Inter', 'sans-serif'],
        headline: ['"Space Grotesk"', 'sans-serif'],
        code: ['"Source Code Pro"', 'monospace'],
      },
      colors: {
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        card: {
          DEFAULT: 'hsl(var(--card))',
          foreground: 'hsl(var(--card-foreground))',
        },
        popover: {
          DEFAULT: 'hsl(var(--popover))',
          foreground: 'hsl(var(--popover-foreground))',
        },
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
        secondary: {
          DEFAULT: 'hsl(var(--secondary))',
          foreground: 'hsl(var(--secondary-foreground))',
        },
        muted: {
          DEFAULT: 'hsl(var(--muted))',
          foreground: 'hsl(var(--muted-foreground))',
        },
        accent: {
          DEFAULT: 'hsl(var(--accent))',
          foreground: 'hsl(var(--accent-foreground))',
        },
        destructive: {
          DEFAULT: 'hsl(var(--destructive))',
          foreground: 'hsl(var(--destructive-foreground))',
        },
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)',
      },
    },
  },
  plugins: [require('tailwindcss-animate')],
} satisfies Config;
```

---

## Langkah 5: Penyusunan Data Portofolio
Kita akan memisahkan data portofolio statis agar kode komponen tetap bersih dan mudah dikelola.

### 1. File: `src/lib/placeholder-images.json`
Buat berkas JSON berisi metadata gambar placeholder yang bersumber dari URL publik atau CDN Anda:

```json
{
  "placeholderImages": [
    {
      "id": "profile-picture",
      "description": "Foto profil Alief.",
      "imageUrl": "https://res.cloudinary.com/dc37spmzj/image/upload/v1763820001/WhatsApp_Image_2025-11-22_at_20.57.45_xxl7n9.jpg",
      "imageHint": "profile picture"
    },
    {
      "id": "project-one",
      "description": "Seorang barista sedang menuangkan seni latte.",
      "imageUrl": "https://res.cloudinary.com/dc37spmzj/image/upload/v1763820031/WhatsApp_Image_2025-11-22_at_20.59.23_etdsxe.jpg",
      "imageHint": "latte art"
    },
    {
      "id": "project-two",
      "description": "Aplikasi Latte Art Lookbook.",
      "imageUrl": "https://res.cloudinary.com/dc37spmzj/image/upload/v1763820881/WhatsApp_Image_2025-11-22_at_21.13.47_jpktzt.jpg",
      "imageHint": "latte art app"
    },
    {
      "id": "project-three",
      "description": "Sebuah kedai kopi dengan suasana yang nyaman.",
      "imageUrl": "https://images.unsplash.com/photo-1447933601403-0c6688de566e?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3NDE5ODJ8MHwxfHNlYXJjaHw1fHxjb2ZmZWUlMjBzaG9wfGVufDB8fHx8MTc2NDA0MTMyOHww&ixlib=rb-4.1.0&q=80&w=1080",
      "imageHint": "coffee shop"
    },
    {
      "id": "project-four",
      "description": "Metode penyeduhan kopi pour-over dari dekat.",
      "imageUrl": "https://res.cloudinary.com/dc37spmzj/image/upload/v1763820032/WhatsApp_Image_2025-11-22_at_20.59.22_esspwi.jpg",
      "imageHint": "pour-over coffee"
    }
  ]
}
```

### 2. File: `src/lib/placeholder-images.ts`
Import JSON di atas dan buat ekspor tipe data gambar:

```typescript
import data from './placeholder-images.json';

export type ImagePlaceholder = {
  id: string;
  description: string;
  imageUrl: string;
  imageHint: string;
};

export const PlaceHolderImages: ImagePlaceholder[] = data.placeholderImages;
```

### 3. File: `src/lib/data.ts`
Tulis seluruh konten data portofolio statis Alief (Barista), mencakup daftar proyek, keahlian menyeduh kopi, seni latte, dan riwayat pengalaman kerja:

```typescript
import {
  Briefcase,
  Coffee,
  GraduationCap,
  Heart,
  Award,
  Github,
  Linkedin,
  Mail,
  Twitter,
} from 'lucide-react';
import type { LucideIcon } from 'lucide-react';
import { PlaceHolderImages } from './placeholder-images';

export const profile = {
  name: 'Alief',
  title: 'Barista Junior & Pecinta Kopi',
  bio: `Seorang barista junior yang antusias, dengan semangat besar untuk belajar seni dan ilmu kopi. Berkomitmen untuk menyajikan kopi terbaik dan memberikan pengalaman menyenangkan bagi pelanggan.`,
  email: 'hello@alief.coffee',
  image: PlaceHolderImages.find((img) => img.id === 'profile-picture')!,
  social: {
    github: 'https://github.com',
    linkedin: 'https://linkedin.com',
    twitter: 'https://twitter.com',
  },
  socialIcons: {
    github: Github,
    linkedin: Linkedin,
    twitter: Twitter,
    mail: Mail,
  },
};

export type Project = {
  title: string;
  description: string;
  technologies: string[];
  links: {
    github: string;
    live: string;
  };
  image: (typeof PlaceHolderImages)[0];
};

export const projects: Project[] = [
  {
    title: 'Blog The Morning Grind',
    description: 'Blog pribadi tempat saya berbagi panduan menyeduh, ulasan biji kopi, dan pemikiran saya tentang industri kopi. Dibangun untuk terhubung dengan sesama pecinta kopi.',
    technologies: ['Contentful', 'Markdown', 'SEO', 'Fotografi'],
    links: { github: '#', live: '#' },
    image: PlaceHolderImages.find((img) => img.id === 'project-one')!,
  },
  {
    title: 'Aplikasi Latte Art Lookbook',
    description: 'Aplikasi web mobile-first yang menampilkan galeri seni latte terbaik saya. Termasuk tips dan tutorial video untuk calon seniman latte.',
    technologies: ['React', 'Vite', 'PWA', 'Penyuntingan Video'],
    links: { github: '#', live: '#' },
    image: PlaceHolderImages.find((img) => img.id === 'project-two')!,
  },
  {
    title: 'Pengoptimal Alur Kerja Kafe',
    description: 'Sistem berbasis Notion untuk melacak inventaris, mengelola jadwal staf, dan merampingkan operasi harian untuk kedai kopi yang sibuk.',
    technologies: ['Notion API', 'Otomatisasi', 'Manajemen Inventaris'],
    links: { github: '#', live: '#' },
    image: PlaceHolderImages.find((img) => img.id === 'project-three')!,
  },
  {
    title: 'Kolaborasi Roaster Lokal',
    description: 'Serangkaian acara pop-up bekerja sama dengan roaster lokal untuk menyoroti biji kopi single-origin yang unik dan metode penyeduhan.',
    technologies: ['Perencanaan Acara', 'Pemasaran Media Sosial', 'Pembangunan Komunitas'],
    links: { github: '#', live: '#' },
    image: PlaceHolderImages.find((img) => img.id === 'project-four')!,
  },
];

export type SkillCategory = {
  name: string;
  icon: LucideIcon;
  skills: {
    name: string;
    level: number;
  }[];
};

export const skills: SkillCategory[] = [
  {
    name: 'Penyeduhan Kopi',
    icon: Coffee,
    skills: [
      { name: 'Ekstraksi Espresso & Dialing-In', level: 95 },
      { name: 'Pour-Over (V60, Chemex)', level: 90 },
      { name: 'Aeropress & French Press', level: 85 },
      { name: 'Ilmu Cold Brew', level: 90 },
      { name: 'Penggiling Manual & Otomatis', level: 98 },
    ],
  },
  {
    name: 'Seni Latte',
    icon: Heart,
    skills: [
      { name: 'Steaming Susu & Microfoam', level: 95 },
      { name: 'Pola Hati & Tulip', level: 90 },
      { name: 'Pola Rosetta & Angsa', level: 80 },
      { name: 'Teknik Free Pouring', level: 85 },
    ],
  },
  {
    name: 'Pelayanan Pelanggan',
    icon: Award,
    skills: [
      { name: 'Pengetahuan & Edukasi Kopi', level: 95 },
      { name: 'Manajemen Pesanan (Sistem POS)', level: 90 },
      { name: 'Membangun Hubungan Baik dengan Pelanggan', level: 100 },
      { name: 'Upselling & Rekomendasi', level: 85 },
    ],
  },
];

export type ExperienceItem = {
  type: 'work' | 'education';
  title: string;
  company: string;
  date: string;
  description: string;
  icon: LucideIcon;
};

export const experience: ExperienceItem[] = [
  {
    type: 'work',
    title: 'Barista',
    company: 'The Daily Grind',
    date: 'Jan 2022 - Sekarang',
    description: 'Menyiapkan dan menyajikan minuman kopi berkualitas. Membantu pelatihan barista baru dan memastikan kepuasan pelanggan.',
    icon: Briefcase,
  },
  {
    type: 'work',
    title: 'Asisten Barista',
    company: 'Artisan Roast Cafe',
    date: 'Jun 2021 - Des 2021',
    description: 'Mendukung tim barista, mempelajari dasar-dasar espresso dan menjaga kebersihan area kerja. Mulai belajar teknik seni latte.',
    icon: Coffee,
  },
  {
    type: 'education',
    title: 'Barista Bersertifikat',
    company: 'Specialty Coffee Association (SCA)',
    date: 'Mei 2021',
    description: 'Menyelesaikan tingkat Foundation Keterampilan Barista SCA, mencakup dasar-dasar asal-usul kopi, penyeduhan, dan kebersihan.',
    icon: GraduationCap,
  },
];

export const navigation = [
  { name: 'Kreasi', href: '#projects' },
  { name: 'Keahlian', href: '#skills' },
  { name: 'Perjalanan', href: '#experience' },
  { name: 'Generator AI', href: '#ai-generator' },
  { name: 'Kontak', href: '#contact' },
];
```

### 4. File: `src/lib/utils.ts`
Fungsi pembantu standar untuk menggabungkan kelas CSS (digunakan oleh Shadcn):

```typescript
import { clsx, type ClassValue } from "clsx"
import { mt, tailwindMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return tailwindMerge(clsx(inputs))
}
```

---

## Langkah 6: Integrasi Genkit AI
Di bagian ini, kita akan membuat modul AI menggunakan Google Genkit untuk menghasilkan *Personal Statement* secara otomatis berdasarkan input user.

### 1. File: `src/ai/genkit.ts`
Inisialisasi Genkit menggunakan plugin Google GenAI dan daftarkan model Gemini 2.5 Flash:

```typescript
import {genkit} from 'genkit';
import {googleAI} from '@genkit-ai/google-genai';

export const ai = genkit({
  plugins: [googleAI()],
  model: 'googleai/gemini-2.5-flash',
});
```

### 2. File: `src/ai/flows/generate-personal-statement.ts`
Definisikan prompt AI dan alur flow menggunakan Zod schema untuk memvalidasi input (skills, experience, targetAudience) dan output:

```typescript
'use server';

import {ai} from '@/ai/genkit';
import {z} from 'genkit';

const GeneratePersonalStatementInputSchema = z.object({
  skills: z.string().describe('Daftar keahlian yang dipisahkan koma.'),
  experience: z.string().describe('Ringkasan pengalaman yang relevan.'),
  targetAudience: z.string().describe('Audiens yang dituju untuk pernyataan pribadi.'),
});

export type GeneratePersonalStatementInput = z.infer<
  typeof GeneratePersonalStatementInputSchema
>;

const GeneratePersonalStatementOutputSchema = z.object({
  personalStatement: z.string().describe('Pernyataan pribadi yang dipersonalisasi yang dihasilkan.'),
});

export type GeneratePersonalStatementOutput = z.infer<
  typeof GeneratePersonalStatementOutputSchema
>;

export async function generatePersonalStatement(
  input: GeneratePersonalStatementInput
): Promise<GeneratePersonalStatementOutput> {
  return generatePersonalStatementFlow(input);
}

const generatePersonalStatementPrompt = ai.definePrompt({
  name: 'generatePersonalStatementPrompt',
  input: {schema: GeneratePersonalStatementInputSchema},
  output: {schema: GeneratePersonalStatementOutputSchema},
  prompt: `Anda adalah seorang penulis pernyataan pribadi ahli. Buat pernyataan pribadi yang menarik berdasarkan informasi berikut:

Keahlian: {{{skills}}}
Pengalaman: {{{experience}}}
Target Audiens: {{{targetAudience}}}

Tulis pernyataan pribadi yang disesuaikan dengan target audiens dan menonjolkan keahlian dan pengalaman yang relevan.`,
});

const generatePersonalStatementFlow = ai.defineFlow(
  {
    name: 'generatePersonalStatementFlow',
    inputSchema: GeneratePersonalStatementInputSchema,
    outputSchema: GeneratePersonalStatementOutputSchema,
  },
  async input => {
    const {output} = await generatePersonalStatementPrompt(input);
    return output!;
  }
);
```

### 3. File: `src/ai/dev.ts`
Buat berkas entry point development untuk mengaktifkan UI debugger lokal Genkit:

```typescript
import { config } from 'dotenv';
config();

import '@/ai/flows/generate-personal-statement.ts';
```

---

## Langkah 7: Server Actions untuk Validasi & AI
Kita membutuhkan jembatan aman di sisi server untuk menangani submit form, melakukan validasi tipe data menggunakan `zod`, dan memanggil flow Genkit AI.

### File: `src/app/actions.ts`
Implementasikan Server Action Next.js dengan dukungan state form (`prevState`) untuk menangani kembalian respons ke klien:

```typescript
'use server';

import {
  generatePersonalStatement,
  type GeneratePersonalStatementInput,
} from '@/ai/flows/generate-personal-statement';
import { z } from 'zod';

const formSchema = z.object({
  skills: z.string().min(10, 'Jelaskan keahlian Anda lebih detail (minimal 10 karakter).'),
  experience: z.string().min(10, 'Jelaskan pengalaman Anda lebih detail (minimal 10 karakter).'),
  targetAudience: z.string().min(5, 'Jelaskan target audiens Anda (minimal 5 karakter).'),
});

type FormState = {
  message: string | null;
  errors: {
    skills?: string[];
    experience?: string[];
    targetAudience?: string[];
  } | null;
  personalStatement: string | null;
};

export async function handleGenerateStatement(
  prevState: FormState,
  formData: FormData
): Promise<FormState> {
  const validatedFields = formSchema.safeParse({
    skills: formData.get('skills'),
    experience: formData.get('experience'),
    targetAudience: formData.get('targetAudience'),
  });

  if (!validatedFields.success) {
    return {
      message: 'Harap isi semua kolom dengan benar.',
      errors: validatedFields.error.flatten().fieldErrors,
      personalStatement: null,
    };
  }

  try {
    const result = await generatePersonalStatement(
      validatedFields.data as GeneratePersonalStatementInput
    );
    return {
      message: 'Sukses!',
      errors: null,
      personalStatement: result.personalStatement,
    };
  } catch (error) {
    console.error('Kesalahan Generasi AI:', error);
    return {
      message: 'Gagal membuat pernyataan pribadi karena kesalahan server. Silakan coba lagi nanti.',
      errors: null,
      personalStatement: null,
    };
  }
}
```

---

## Langkah 8: Membuat Komponen UI Portofolio
Kita akan membangun komponen modular di folder `src/components/`.

### 1. File: `src/components/copy-button.tsx`
Tombol pembantu untuk menyalin teks yang dihasilkan AI ke clipboard dengan feedback visual (ikon centang hijau):

```typescript
'use client';

import { useState, useEffect } from 'react';
import { Check, Copy } from 'lucide-react';
import { Button } from '@/components/ui/button';
import { useToast } from '@/hooks/use-toast';
import { cn } from '@/lib/utils';

export function CopyButton({ textToCopy, className }: { textToCopy: string; className?: string }) {
  const [hasCopied, setHasCopied] = useState(false);
  const { toast } = useToast();

  useEffect(() => {
    if (hasCopied) {
      const timer = setTimeout(() => {
        setHasCopied(false);
      }, 2000);
      return () => clearTimeout(timer);
    }
  }, [hasCopied]);

  const copyToClipboard = () => {
    if (!textToCopy) return;
    navigator.clipboard.writeText(textToCopy).then(() => {
      setHasCopied(true);
      toast({
        title: 'Disalin ke clipboard!',
        description: "Anda sekarang dapat menempelkan pernyataan pribadi.",
      });
    }).catch(err => {
      console.error('Gagal menyalin teks: ', err);
      toast({
        title: 'Gagal menyalin',
        description: 'Tidak dapat menyalin teks ke clipboard.',
        variant: 'destructive'
      });
    });
  };

  return (
    <Button size="icon" variant="ghost" onClick={copyToClipboard} disabled={!textToCopy} className={cn(className)}>
      <span className="sr-only">Salin</span>
      {hasCopied ? <Check className="h-4 w-4 text-emerald-500" /> : <Copy className="h-4 w-4" />}
    </Button>
  );
}
```

### 2. File: `src/components/header.tsx`
Header navigasi yang responsif, dilengkapi menu laci (*Drawer*) khusus ponsel cerdas menggunakan komponen Shadcn Sheet:

```typescript
'use client';

import { useState } from 'react';
import Link from 'next/link';
import { Button } from '@/components/ui/button';
import { Sheet, SheetContent, SheetTrigger } from '@/components/ui/sheet';
import { Menu, Bot } from 'lucide-react';
import { navigation } from '@/lib/data';

export function Header() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <header className="sticky top-0 z-50 w-full border-b bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/60">
      <div className="container flex h-14 items-center justify-between">
        <Link href="/" className="flex items-center space-x-2">
          <Bot className="h-6 w-6 text-primary" />
          <span className="font-bold font-headline">PersonaCraft</span>
        </Link>

        <nav className="hidden items-center gap-6 md:flex">
          {navigation.map((item) => (
            <Link
              key={item.name}
              href={item.href}
              className="text-sm font-medium text-muted-foreground transition-colors hover:text-primary"
            >
              {item.name}
            </Link>
          ))}
        </nav>

        <div className="flex items-center gap-2">
           <Button asChild className="hidden md:flex">
            <a href="#contact">Hubungi Saya</a>
          </Button>
          <Sheet open={isOpen} onOpenChange={setIsOpen}>
            <SheetTrigger asChild className="md:hidden">
              <Button variant="ghost" size="icon" className="md:hidden">
                <Menu className="h-6 w-6" />
                <span className="sr-only">Buka Menu</span>
              </Button>
            </SheetTrigger>
            <SheetContent side="left" className="pr-0">
              <Link href="/" className="mr-6 flex items-center space-x-2" onClick={() => setIsOpen(false)}>
                <Bot className="h-6 w-6 text-primary" />
                <span className="font-bold font-headline">PersonaCraft</span>
              </Link>
              <div className="my-4 flex h-[calc(100vh-8rem)] flex-col space-y-3 pb-10 pl-6">
                  {navigation.map((item) => (
                    <Link
                      key={item.name}
                      href={item.href}
                      onClick={() => setIsOpen(false)}
                      className="text-muted-foreground hover:text-primary"
                    >
                      {item.name}
                    </Link>
                  ))}
                   <Button asChild>
                    <a href="#contact" onClick={() => setIsOpen(false)}>Hubungi Saya</a>
                  </Button>
              </div>
            </SheetContent>
          </Sheet>
        </div>
      </div>
    </header>
  );
}
```

### 3. File: `src/components/footer.tsx`
Bagian bawah halaman web dengan hak cipta dinamis:

```typescript
'use client';

import { useState, useEffect } from 'react';
import Link from 'next/link';
import { Button } from '@/components/ui/button';
import { profile } from '@/lib/data';

export function Footer() {
  const [currentYear, setCurrentYear] = useState(new Date().getFullYear());
  const [isMounted, setIsMounted] = useState(false);

  useEffect(() => {
    setIsMounted(true);
    setCurrentYear(new Date().getFullYear());
  }, []);

  if (!isMounted) {
    return null;
  }

  return (
    <footer className="border-t">
      <div className="container flex flex-col items-center justify-between gap-4 py-10 md:h-24 md:flex-row md:py-0">
        <div className="flex flex-col items-center gap-4 px-8 md:flex-row md:gap-2 md:px-0">
          <p className="text-center text-sm leading-loose text-muted-foreground md:text-left">
            &copy; {currentYear} {profile.name}. Semua Hak Dilindungi.
          </p>
        </div>
        <div className="flex items-center gap-2">
          {Object.entries(profile.social).map(([key, href]) => {
            const Icon = profile.socialIcons[key as keyof typeof profile.socialIcons];
            return (
              <Button key={key} variant="ghost" size="icon" asChild>
                <Link href={href} target="_blank" rel="noopener noreferrer">
                  <Icon className="h-5 w-5" />
                  <span className="sr-only">{key}</span>
                </Link>
              </Button>
            );
          })}
        </div>
      </div>
    </footer>
  );
}
```

### 4. File: `src/components/sections/hero.tsx`
Tampilan Hero di atas lipatan (*Above-the-fold*) untuk menyambut pengunjung:

```typescript
import Link from 'next/link';
import Image from 'next/image';
import { Button } from '@/components/ui/button';
import { profile } from '@/lib/data';

export function Hero() {
  return (
    <section id="home" className="bg-secondary/50 border-b flex items-center justify-center">
      <div className="container flex flex-col items-center justify-center space-y-4 text-center">
        <div className="flex flex-col items-center space-y-6">
          {profile.image && (
            <div className="relative w-32 h-32 rounded-full overflow-hidden">
              <Image
                src={profile.image.imageUrl}
                alt={profile.name}
                fill
                className="object-cover"
                data-ai-hint={profile.image.imageHint}
              />
            </div>
          )}
          <h1 className="text-4xl font-headline font-bold tracking-tighter sm:text-5xl md:text-6xl lg:text-7xl">
            {profile.name}
          </h1>
          <p className="text-primary font-medium">{profile.title}</p>
          <p className="max-w-[700px] text-muted-foreground md:text-xl">
            {profile.bio}
          </p>
          <div className="flex gap-4">
            <Button asChild>
              <a href="#projects">Lihat Kreasi Saya</a>
            </Button>
            <Button variant="outline" asChild>
              <a href={`mailto:${profile.email}`}>
                <profile.socialIcons.mail className="mr-2 h-4 w-4" />
                <span>Hubungi Saya</span>
              </a>
            </Button>
          </div>
          <div className="flex items-center gap-2">
            {Object.entries(profile.social).map(([key, href]) => {
              const Icon = profile.socialIcons[key as keyof typeof profile.socialIcons];
              return (
                <Button key={key} variant="ghost" size="icon" asChild>
                  <Link href={href} target="_blank" rel="noopener noreferrer">
                    <Icon className="h-5 w-5 text-muted-foreground hover:text-foreground" />
                    <span className="sr-only">{key}</span>
                  </Link>
                </Button>
              );
            })}
          </div>
        </div>
      </div>
    </section>
  );
}
```

### 5. File: `src/components/sections/projects.tsx`
Menyajikan seluruh karya barista Alief dalam tata letak kartu grid:

```typescript
import Image from 'next/image';
import Link from 'next/link';
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import { projects } from '@/lib/data';
import { Github, ExternalLink } from 'lucide-react';

export function Projects() {
  return (
    <section id="projects" className="border-b flex justify-center">
      <div className="container">
        <div className="flex flex-col items-center text-center space-y-4 mb-12">
          <h2 className="text-3xl font-bold font-headline tracking-tighter sm:text-4xl md:text-5xl">
            Kreasi Unggulan
          </h2>
          <p className="max-w-[900px] text-muted-foreground md:text-xl/relaxed lg:text-base/relaxed xl:text-xl/relaxed">
            Pilihan proyek terkait kopi saya. Masing-masing menunjukkan dedikasi saya pada keahlian dan hasrat saya untuk membagikannya dengan orang lain.
          </p>
        </div>
        <div className="grid gap-6 md:grid-cols-1 lg:grid-cols-2 justify-items-center">
          {projects.map((project) => (
            <Card key={project.title} className="flex flex-col max-w-lg">
              <CardHeader>
                <div className="relative w-full h-48 mb-4 rounded-lg overflow-hidden">
                  <Image
                    src={project.image.imageUrl}
                    alt={project.title}
                    fill
                    className="object-cover"
                    data-ai-hint={project.image.imageHint}
                  />
                </div>
                <CardTitle className="font-headline">{project.title}</CardTitle>
                <CardDescription>{project.description}</CardDescription>
              </CardHeader>
              <CardContent className="flex-grow">
                <div className="flex flex-wrap gap-2">
                  {project.technologies.map((tech) => (
                    <Badge key={tech} variant="secondary">
                      {tech}
                    </Badge>
                  ))}
                </div>
              </CardContent>
              <CardFooter className="flex justify-start gap-4">
                <Button variant="outline" asChild>
                  <Link href={project.links.github} target="_blank">
                    <Github className="mr-2 h-4 w-4" />
                    <span>Pelajari Lebih Lanjut</span>
                  </Link>
                </Button>
                <Button asChild>
                  <Link href={project.links.live} target="_blank">
                    <ExternalLink className="mr-2 h-4 w-4" />
                    <span>Lihat Proyek</span>
                  </Link>
                </Button>
              </CardFooter>
            </Card>
          ))}
        </div>
      </div>
    </section>
  );
}
```

### 6. File: `src/components/sections/skills.tsx`
Visualisasi keahlian barista (teknik manual brewing, latte art, hospitality) menggunakan visualisasi progress bar:

```typescript
import {
  Card,
  CardContent,
  CardHeader,
  CardTitle,
} from '@/components/ui/card';
import { Progress } from '@/components/ui/progress';
import { skills } from '@/lib/data';

export function Skills() {
  return (
    <section id="skills" className="bg-secondary/50 border-b flex justify-center">
      <div className="container">
        <div className="flex flex-col items-center text-center space-y-4 mb-12">
          <h2 className="text-3xl font-bold font-headline tracking-tighter sm:text-4xl md:text-5xl">
            Keahlian Barista Saya
          </h2>
          <p className="max-w-[900px] text-muted-foreground md:text-xl/relaxed lg:text-base/relaxed xl:text-xl/relaxed">
            Saya memiliki beragam keahlian, mulai dari pengetahuan teknis menyeduh hingga seni menciptakan suasana kafe yang ramah.
          </p>
        </div>
        <div className="grid gap-6 md:grid-cols-2 lg:grid-cols-3 justify-items-center">
          {skills.map((category) => (
            <Card key={category.name} className="w-full max-w-lg">
              <CardHeader>
                <category.icon className="h-6 w-6 text-primary mb-2" />
                <CardTitle className="font-headline">{category.name}</CardTitle>
              </CardHeader>
              <CardContent className="space-y-4">
                {category.skills.map((skill) => (
                  <div key={skill.name}>
                    <div className="flex justify-between mb-1">
                      <p className="text-sm font-medium">{skill.name}</p>
                      <p className="text-sm text-muted-foreground">{skill.level}%</p>
                    </div>
                    <Progress value={skill.level} aria-label={`${skill.name} proficiency`} />
                  </div>
                ))}
              </CardContent>
            </Card>
          ))}
        </div>
      </div>
    </section>
  );
}
```

### 7. File: `src/components/sections/experience.tsx`
Timeline vertikal interaktif yang menyajikan tonggak penting karir Alief:

```typescript
import { experience } from '@/lib/data';

export function Experience() {
  return (
    <section id="experience" className="border-b flex justify-center">
      <div className="container">
        <div className="flex flex-col items-center text-center space-y-4 mb-16">
          <h2 className="text-3xl font-bold font-headline tracking-tighter sm:text-4xl md:text-5xl">
            Perjalanan Saya di Dunia Kopi
          </h2>
          <p className="max-w-[900px] text-muted-foreground md:text-xl/relaxed lg:text-base/relaxed xl:text-xl/relaxed">
            Dari tegukan pertama hingga menjadi kepala barista, inilah momen-momen penting yang telah membentuk karir dan hasrat saya terhadap kopi.
          </p>
        </div>
        <div className="relative">
          <div className="absolute left-1/2 -translate-x-1/2 w-0.5 h-full bg-border" aria-hidden="true"></div>
          {experience.map((item, index) => (
            <div key={item.title} className="relative mb-12">
              <div className={`flex items-center ${index % 2 === 0 ? 'justify-start' : 'justify-end'}`}>
                <div className={`w-full max-w-lg ${index % 2 === 0 ? 'text-right pr-8 ml-auto' : 'text-left pl-8 mr-auto'}`}>
                  <div className="p-4 rounded-lg border bg-card text-card-foreground shadow-sm">
                    <h3 className="text-lg font-bold font-headline">{item.title}</h3>
                    <p className="text-sm font-semibold text-primary">{item.company}</p>
                    <p className="text-xs text-muted-foreground mb-2">{item.date}</p>
                    <p className="text-sm text-muted-foreground">{item.description}</p>
                  </div>
                </div>
              </div>
              <div className="absolute top-1/2 -translate-y-1/2 left-1/2 -translate-x-1/2 w-10 h-10 bg-primary rounded-full flex items-center justify-center">
                <item.icon className="w-5 h-5 text-primary-foreground" />
              </div>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

### 8. File: `src/components/sections/ai-generator.tsx`
Komponen utama generator AI. Bagian ini berinteraksi langsung dengan Server Action Next.js menggunakan hook React 19 `useActionState` dan `useFormStatus`:

```typescript
'use client';

import { useActionState, useEffect, useRef, useState } from 'react';
import { useFormStatus } from 'react-dom';
import { handleGenerateStatement } from '@/app/actions';
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from '@/components/ui/card';
import { Label } from '@/components/ui/label';
import { Textarea } from '@/components/ui/textarea';
import { Bot, Loader2 } from 'lucide-react';
import { useToast } from '@/hooks/use-toast';
import { CopyButton } from '../copy-button';

const initialState = {
  message: null,
  errors: null,
  personalStatement: null,
};

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <Button type="submit" disabled={pending} className="w-full">
      {pending ? <Loader2 className="mr-2 h-4 w-4 animate-spin" /> : <Bot className="mr-2 h-4 w-4" />}
      {pending ? 'Menghasilkan...' : 'Hasilkan Pernyataan'}
    </Button>
  );
}

export function AiGenerator() {
  const [state, formAction] = useActionState(handleGenerateStatement, initialState);
  const { toast } = useToast();
  const formRef = useRef<HTMLFormElement>(null);
  const [generatedStatement, setGeneratedStatement] = useState<string | null>(null);

  useEffect(() => {
    if (state.message?.startsWith('Sukses')) {
      toast({
        title: 'Pernyataan Dihasilkan!',
        description: 'Pernyataan pribadi Anda telah berhasil dibuat.',
      });
      setGeneratedStatement(state.personalStatement);
      formRef.current?.reset();
    } else if (state.message) {
      toast({
        title: 'Error',
        description: state.message,
        variant: 'destructive',
      });
    }
  }, [state, toast]);

  return (
    <section id="ai-generator" className="bg-secondary/50 border-b flex justify-center">
      <div className="container">
        <div className="flex flex-col items-center text-center space-y-4 mb-12">
          <h2 className="text-3xl font-bold font-headline tracking-tighter sm:text-4xl md:text-5xl">
            Generator Pernyataan Pribadi AI
          </h2>
          <p className="max-w-[900px] text-muted-foreground md:text-xl/relaxed lg:text-base/relaxed xl:text-xl/relaxed">
            Kesulitan dengan pernyataan pribadi Anda? Gunakan alat AI ini untuk menghasilkan draf yang disesuaikan dengan keahlian, pengalaman, dan target audiens Anda.
          </p>
        </div>
        <div className="grid lg:grid-cols-2 gap-8 items-start">
          <Card>
            <form action={formAction} ref={formRef}>
              <CardHeader>
                <CardTitle className="font-headline">Informasi Anda</CardTitle>
                <CardDescription>Berikan detail untuk mempersonalisasi pernyataan Anda.</CardDescription>
              </CardHeader>
              <CardContent className="space-y-4">
                <div className="space-y-2">
                  <Label htmlFor="skills">Keahlian</Label>
                  <Textarea
                    id="skills"
                    name="skills"
                    placeholder="misalnya, Ekstraksi Espresso, Seni Latte Rosetta, Manual Brewing V60..."
                    rows={3}
                    required
                  />
                  {state.errors?.skills && <p className="text-sm text-destructive">{state.errors.skills[0]}</p>}
                </div>
                <div className="space-y-2">
                  <Label htmlFor="experience">Ringkasan Pengalaman</Label>
                  <Textarea
                    id="experience"
                    name="experience"
                    placeholder="Jelaskan secara singkat riwayat kerja, kafe tempat bekerja, dan sertifikasi barista Anda."
                    rows={5}
                    required
                  />
                   {state.errors?.experience && <p className="text-sm text-destructive">{state.errors.experience[0]}</p>}
                </div>
                <div className="space-y-2">
                  <Label htmlFor="targetAudience">Target Audiens</Label>
                  <Textarea
                    id="targetAudience"
                    name="targetAudience"
                    placeholder="misalnya, Manajer kafe specialty coffee, juri kompetisi barista..."
                    rows={2}
                    required
                  />
                  {state.errors?.targetAudience && <p className="text-sm text-destructive">{state.errors.targetAudience[0]}</p>}
                </div>
              </CardContent>
              <CardFooter>
                <SubmitButton />
              </CardFooter>
            </form>
          </Card>
          <Card className="min-h-[400px] flex flex-col">
            <CardHeader className="flex flex-row items-center justify-between">
              <div>
                <CardTitle className="font-headline">Pernyataan yang Dihasilkan</CardTitle>
                <CardDescription>Pernyataan pribadi buatan AI Anda akan muncul di sini.</CardDescription>
              </div>
              <CopyButton textToCopy={generatedStatement || ''} />
            </CardHeader>
            <CardContent className="flex-1">
              <Textarea
                readOnly
                value={generatedStatement || ''}
                placeholder="Menunggu pembuatan..."
                className="w-full h-full resize-none text-base bg-secondary/20"
              />
            </CardContent>
          </Card>
        </div>
      </div>
    </section>
  );
}
```

### 9. File: `src/components/sections/contact.tsx`
Formulir kontak modern dengan penanganan validasi instan klien menggunakan React Hook Form dan Zod:

```typescript
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import * as z from 'zod';
import { Button } from '@/components/ui/button';
import { Form, FormControl, FormField, FormItem, FormLabel, FormMessage } from '@/components/ui/form';
import { Input } from '@/components/ui/input';
import { Textarea } from '@/components/ui/textarea';
import { useToast } from '@/hooks/use-toast';
import { Send } from 'lucide-react';

const formSchema = z.object({
  name: z.string().min(2, { message: 'Nama harus memiliki setidaknya 2 karakter.' }),
  email: z.string().email({ message: 'Harap masukkan alamat email yang valid.' }),
  message: z.string().min(10, { message: 'Pesan harus memiliki setidaknya 10 karakter.' }),
});

export function Contact() {
  const { toast } = useToast();
  const form = useForm<z.infer<typeof formSchema>>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      name: '',
      email: '',
      message: '',
    },
  });

  function onSubmit(values: z.infer<typeof formSchema>) {
    console.log(values);
    toast({
      title: 'Pesan Terkirim!',
      description: "Terima kasih telah menghubungi. Saya akan segera menghubungi Anda kembali.",
    });
    form.reset();
  }

  return (
    <section id="contact" className="flex items-center justify-center">
      <div className="container">
        <div className="flex flex-col items-center text-center space-y-4 mb-12">
          <h2 className="text-3xl font-bold font-headline tracking-tighter sm:text-4xl md:text-5xl">
            Hubungi Saya
          </h2>
          <p className="max-w-[900px] text-muted-foreground md:text-xl/relaxed lg:text-base/relaxed xl:text-xl/relaxed">
            Punya pertanyaan, proposal proyek, atau hanya ingin menyapa? Saya ingin mendengar dari Anda.
          </p>
        </div>
        <div className="mx-auto max-w-xl">
          <Form {...form}>
            <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
              <FormField
                control={form.control}
                name="name"
                render={({ field }) => (
                  <FormItem>
                    <FormLabel>Nama</FormLabel>
                    <FormControl>
                      <Input placeholder="Nama Anda" {...field} />
                    </FormControl>
                    <FormMessage />
                  </FormItem>
                )}
              />
              <FormField
                control={form.control}
                name="email"
                render={({ field }) => (
                  <FormItem>
                    <FormLabel>Email</FormLabel>
                    <FormControl>
                      <Input placeholder="email.anda@contoh.com" {...field} />
                    </FormControl>
                    <FormMessage />
                  </FormItem>
                )}
              />
              <FormField
                control={form.control}
                name="message"
                render={({ field }) => (
                  <FormItem>
                    <FormLabel>Pesan</FormLabel>
                    <FormControl>
                      <Textarea placeholder="Pesan Anda..." rows={5} {...field} />
                    </FormControl>
                    <FormMessage />
                  </FormItem>
                )}
              />
              <Button type="submit" className="w-full">
                <Send className="mr-2 h-4 w-4" />
                Kirim Pesan
              </Button>
            </form>
          </Form>
        </div>
      </div>
    </section>
  );
}
```

---

## Langkah 9: Mengatur Halaman Utama & Layout
Langkah terakhir dalam membangun komponen kode adalah menyatukannya ke layout dan halaman utama.

### 1. File: `src/app/layout.tsx`
Muat font Google Fonts premium secara asinkron dan tambahkan komponen `<Toaster />` agar notifikasi popup bekerja:

```typescript
import type {Metadata} from 'next';
import './globals.css';
import { Toaster } from "@/components/ui/toaster"

export const metadata: Metadata = {
  title: 'Alief - Pengrajin Kopi',
  description: 'Jelajahi portofolio seorang barista yang bersemangat, menampilkan keahlian dalam menyeduh kopi, seni latte, dan pengalaman pelanggan.',
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="id" className="!scroll-smooth dark">
      <head>
        <link rel="preconnect" href="https://fonts.googleapis.com" />
        <link rel="preconnect" href="https://fonts.gstatic.com" crossOrigin="" />
        <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet" />
        <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&display=swap" rel="stylesheet" />
        <link href="https://fonts.googleapis.com/css2?family=Source+Code+Pro:wght@400;500&display=swap" rel="stylesheet" />
      </head>
      <body className="font-body antialiased">
        {children}
        <Toaster />
      </body>
    </html>
  );
}
```

### 2. File: `src/app/page.tsx`
Impor semua bagian komponen landing page yang telah kita buat sebelumnya:

```typescript
import { Header } from '@/components/header';
import { Footer } from '@/components/footer';
import { Hero } from '@/components/sections/hero';
import { Projects } from '@/components/sections/projects';
import { Skills } from '@/components/sections/skills';
import { Experience } from '@/components/sections/experience';
import { AiGenerator } from '@/components/sections/ai-generator';
import { Contact } from '@/components/sections/contact';

export default function Home() {
  return (
    <div className="flex min-h-dvh flex-col bg-background">
      <Header />
      <main className="flex-1">
        <Hero />
        <Projects />
        <Skills />
        <Experience />
        <AiGenerator />
        <Contact />
      </main>
      <Footer />
    </div>
  );
}
```

---

## Langkah 10: Uji Coba & Menjalankan Proyek

### 1. File: `.env`
Buat file baru di root direktori Anda bernama `.env` dan masukkan API key Gemini Anda:

```env
GEMINI_API_KEY=AIzaSy...your_gemini_api_key_here
```

### 2. Menjalankan Server Utama
Jalankan dev server Next.js Anda:

```bash
npm run dev
```

Secara default, Next.js akan berjalan di port `3000` (atau port `9002` jika Anda menggunakan konfigurasi `package.json` yang disesuaikan). Buka `http://localhost:9002` di browser Anda untuk melihat hasilnya.

### 3. Menjalankan Genkit Developer Playground
Untuk menguji flow AI Anda di UI khusus, jalankan:

```bash
npm run genkit:dev
```

UI pengujian Genkit akan terbuka di `http://localhost:4000`, memungkinkan Anda memasukkan parameter pengujian secara visual dan melihat respons yang dihasilkan model Gemini secara real-time.

---

### Selesai! 🎉
Anda sekarang telah berhasil membuat website portofolio interaktif Next.js terintegrasi AI, yang menyajikan portofolio barista Alief secara premium. Anda siap men-deploy proyek ini ke platform seperti Firebase App Hosting, Vercel, atau Netlify!
