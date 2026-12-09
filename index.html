import React, { useState, useEffect, useMemo } from 'react';
import {
  Search,
  MapPin,
  Calendar,
  Clock,
  Ticket,
  User,
  ShieldCheck,
  Heart,
  ChevronLeft,
  ChevronRight,
  Plus,
  Minus,
  CheckCircle2,
  Sparkles,
  TrendingUp,
  Users,
  Edit3,
  Trash2,
  QrCode,
  CreditCard,
  Award,
  X,
  SlidersHorizontal,
  Music,
  LogOut,
  Check,
  AlertCircle,
  BarChart3,
  Tag,
  Smartphone
} from 'lucide-react';

/**
 * STAGE.ID - Aplikasi Pemesanan Tiket Konser Indonesia
 * Single-file React application with:
 * - Complete Indonesian concert lineup (Dec 2026 - May 2027)
 * - Search, city filter (Semua Kota, Jakarta, Tangerang, Bandung, Surabaya, Yogyakarta), & genre filter
 * - Event detail modal/view, tier/seat selection, quantity stepper, promo/member discount, instant checkout
 * - Digital E-Ticket Wallet with interactive QR code & ticket details
 * - Member profile & loyalty tiers (Silver / Gold / VIP Pass), points, saved wishlist, booking history, profile switcher
 * - Admin Panel to add concerts, edit prices/stock, toggle status, view sales & revenue metrics, manage members & bookings
 */

// Helper format Rupiah
const formatIDR = (amount) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  }).format(amount || 0);
};

// Format tanggal Indonesia
const formatDateID = (dateStr) => {
  const options = { day: 'numeric', month: 'short', year: 'numeric' };
  try {
    const d = new Date(dateStr + 'T00:00:00');
    return d.toLocaleDateString('id-ID', options);
  } catch {
    return dateStr;
  }
};

// Data awal konser Indonesia (Desember 2026 - Mei 2027)
const INITIAL_CONCERTS = [
  {
    id: 'dwp-2026',
    title: 'Djakarta Warehouse Project 2026',
    artist: 'Various International & Local DJs',
    genre: 'EDM & Festival',
    city: 'Jakarta',
    venue: 'JIEXPO Kemayoran, Jakarta',
    date: '2026-12-11',
    endDate: '2026-12-13',
    time: '17:00 WIB',
    status: 'On Sale',
    featured: true,
    accent: 'from-fuchsia-600 via-purple-600 to-cyan-500',
    tagColor: 'bg-fuchsia-500/20 text-fuchsia-300 border-fuchsia-500/40',
    description:
      'Festival musik elektronik terbesar di Asia Tenggara kembali menghentak Jakarta selama 3 hari penuh dengan tata cahaya laser spektakuler, panggung megah, dan deretan headliner kelas dunia.',
    tiers: [
      { id: 'ga-3d', name: 'GA 3-Day Pass', price: 2450000, stock: 180, benefit: 'Akses 3 hari seluruh area GA & festival village' },
      { id: 'vip-3d', name: 'VIP 3-Day Pass', price: 4200000, stock: 65, benefit: 'Jalur masuk khusus, viewing deck VIP & lounge' },
      { id: 'vvip-sofa', name: 'VVIP Gold Sofa (4 Pax)', price: 18500000, stock: 12, benefit: 'Sofa privat, botol & layanan butler eksklusif' },
    ],
  },
  {
    id: 'kickfest-bandung-2026',
    title: 'KICKFEST Rediscover',
    artist: 'Indie & Clothing Showcase Lineup',
    genre: 'Indie & Rock',
    city: 'Bandung',
    venue: 'Laswi Heritage, Bandung',
    date: '2026-12-18',
    endDate: '2026-12-20',
    time: '13:00 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-amber-500 via-orange-600 to-rose-600',
    tagColor: 'bg-amber-500/20 text-amber-300 border-amber-500/40',
    description:
      'Perpaduan ikonik antara panggung musik independen lintas generasi dan pameran kreatif/clothing lokal terbesar di kota kembang, Laswi Heritage Bandung.',
    tiers: [
      { id: 'day-pass', name: 'Daily Festival Pass', price: 185000, stock: 320, benefit: 'Akses area musik & bazaar kreatif 1 hari' },
      { id: 'bundle-3d', name: '3-Day Explorer Pass', price: 450000, stock: 110, benefit: 'Akses penuh 3 hari + merchandise eksklusif' },
    ],
  },
  {
    id: 'iwan-ebiet-premiere-soul-8',
    title: 'Konser Iwan Fals & Ebiet G. Ade - The Premiere Soul 8',
    artist: 'Iwan Fals & Ebiet G. Ade',
    genre: 'Folk & Legenda',
    city: 'Jakarta',
    venue: 'The Kasablanka Hall, Jakarta',
    date: '2026-12-22',
    endDate: '2026-12-22',
    time: '20:00 WIB',
    status: 'Almost Sold Out',
    featured: true,
    accent: 'from-emerald-600 via-teal-600 to-cyan-700',
    tagColor: 'bg-emerald-500/20 text-emerald-300 border-emerald-500/40',
    description:
      'Pertemuan bersejarah dua maestro lagu balada dan cerita kehidupan Indonesia dalam balutan aransemen orkestra intim di The Kasablanka Hall.',
    tiers: [
      { id: 'silver-seat', name: 'Silver Seating', price: 850000, stock: 55, benefit: 'Kursi bernomor di area Silver' },
      { id: 'gold-seat', name: 'Gold Seating', price: 1450000, stock: 28, benefit: 'Kursi bernomor strategis + booklet konser' },
      { id: 'diamond-vip', name: 'Diamond VIP', price: 2650000, stock: 9, benefit: 'Baris terdepan, welcome drink & souvenir eksklusif' },
    ],
  },
  {
    id: 'bts-world-tour-2026-jkt',
    title: 'BTS World Tour 2026 in Jakarta',
    artist: 'BTS',
    genre: 'K-Pop',
    city: 'Jakarta',
    venue: 'Gelora Bung Karno (GBK) Stadium, Jakarta',
    date: '2026-12-27',
    endDate: '2026-12-28',
    time: '19:00 WIB',
    status: 'Almost Sold Out',
    featured: true,
    accent: 'from-violet-600 via-purple-600 to-pink-500',
    tagColor: 'bg-purple-500/20 text-purple-300 border-purple-500/40',
    description:
      'Tur dunia spektakuler BTS menyambangi Stadion Utama Gelora Bung Karno dengan produksi panggung 360 derajat, koreografi ikonik, dan kejutan spesial akhir tahun.',
    tiers: [
      { id: 'cat-3', name: 'CAT 3 (Upper Bowl)', price: 2100000, stock: 140, benefit: 'Kursi bernomor tribun atas dengan layar raksasa' },
      { id: 'cat-1', name: 'CAT 1 (Lower Bowl)', price: 3800000, stock: 45, benefit: 'Kursi bernomor tribun bawah dekat panggung' },
      { id: 'vip-soundcheck', name: 'VIP Soundcheck Package', price: 5600000, stock: 16, benefit: 'Akses soundcheck, lanyard VIP & antrean prioritas' },
    ],
  },
  {
    id: 'odyssey-nye-2027',
    title: 'ODYSSEY: New Year’s Eve Concert 2027',
    artist: 'Tulus, Kahitna, Sal Priadi & Guests',
    genre: 'Pop & Soul',
    city: 'Tangerang',
    venue: 'ICE BSD City, Tangerang',
    date: '2026-12-31',
    endDate: '2027-01-01',
    time: '19:30 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-sky-500 via-indigo-600 to-fuchsia-600',
    tagColor: 'bg-sky-500/20 text-sky-300 border-sky-500/40',
    description:
      'Rayakan pergantian tahun menuju 2027 bersama jajaran penyanyi papan atas tanah air dan pertunjukan hitung mundur kembang api megah di ICE BSD.',
    tiers: [
      { id: 'fest-ga', name: 'Festival GA', price: 750000, stock: 250, benefit: 'Akses area festival utama & countdown show' },
      { id: 'tribune-vip', name: 'Tribune VIP', price: 1550000, stock: 75, benefit: 'Kursi nyaman berpemandangan penuh ke panggung' },
    ],
  },
  {
    id: 'nflying-live-surabaya-jkt',
    title: 'N.Flying LIVE: Into The Light',
    artist: 'N.Flying',
    genre: 'K-Pop & Band',
    city: 'Surabaya',
    venue: 'Jawa Pos Arena, Surabaya',
    date: '2027-01-16',
    endDate: '2027-01-16',
    time: '19:00 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-rose-500 via-red-500 to-amber-500',
    tagColor: 'bg-rose-500/20 text-rose-300 border-rose-500/40',
    description:
      'Band rock-pop asal Korea Selatan N.Flying membawakan energi meledak-ledak dan vokal memukau untuk N.Fia di Jawa Pos Arena Surabaya.',
    tiers: [
      { id: 'blue-ga', name: 'BLUE Standing', price: 1450000, stock: 120, benefit: 'Area berdiri dekat panggung utama' },
      { id: 'pink-seat', name: 'PINK Seating', price: 1950000, stock: 60, benefit: 'Kursi bernomor eksklusif' },
      { id: 'nfia-vip', name: 'N.Fia VIP Package', price: 2950000, stock: 20, benefit: 'Hi-Bye session & photocard eksklusif' },
    ],
  },
  {
    id: 'nflying-live-jakarta',
    title: 'N.Flying LIVE Encore: Hall Basket Senayan',
    artist: 'N.Flying',
    genre: 'K-Pop & Band',
    city: 'Jakarta',
    venue: 'Hall Basket Senayan, Jakarta',
    date: '2027-01-19',
    endDate: '2027-01-19',
    time: '19:30 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-orange-500 via-pink-600 to-purple-600',
    tagColor: 'bg-orange-500/20 text-orange-300 border-orange-500/40',
    description:
      'Lanjutan tur konser N.Flying di Jakarta dengan setlist spesial dan interaksi hangat bersama penggemar di Hall Basket Senayan.',
    tiers: [
      { id: 'ga-floor', name: 'Festival Floor', price: 1500000, stock: 130, benefit: 'Akses lantai festival' },
      { id: 'vip-tribune', name: 'VIP Tribune', price: 2450000, stock: 50, benefit: 'Kursi tribun premium + official poster' },
    ],
  },
  {
    id: 'bigbang-world-tour-jis',
    title: 'BIGBANG World Tour: Eternal Crown',
    artist: 'BIGBANG',
    genre: 'K-Pop',
    city: 'Jakarta',
    venue: 'Jakarta International Stadium (JIS), Jakarta',
    date: '2027-01-30',
    endDate: '2027-01-31',
    time: '18:30 WIB',
    status: 'Almost Sold Out',
    featured: true,
    accent: 'from-yellow-500 via-amber-500 to-purple-700',
    tagColor: 'bg-yellow-500/20 text-yellow-300 border-yellow-500/40',
    description:
      'Ikon legendaris K-Pop BIGBANG kembali mengguncang Jakarta International Stadium dengan deretan lagu hits sepanjang masa dan visual panggung kelas dunia.',
    tiers: [
      { id: 'cat-2', name: 'CAT 2 Seating', price: 2350000, stock: 95, benefit: 'Kursi bernomor tribun JIS' },
      { id: 'vip-pit', name: 'Crown VIP Pit', price: 4650000, stock: 24, benefit: 'Area pit eksklusif + Crown lightstick pouch' },
    ],
  },
  {
    id: 'akmu-asia-tour-kasablanka',
    title: 'AKMU Asia Tour: Wonderland',
    artist: 'AKMU (Lee Chanhyuk & Lee Suhyun)',
    genre: 'K-Pop & Indie',
    city: 'Jakarta',
    venue: 'The Kasablanka Hall, Jakarta',
    date: '2027-02-12',
    endDate: '2027-02-12',
    time: '19:30 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-teal-400 via-cyan-500 to-blue-600',
    tagColor: 'bg-teal-500/20 text-teal-300 border-teal-500/40',
    description:
      'Duo kakak-adik berbakat AKMU hadir menyuguhkan harmoni vokal Suhyun dan lirik puitis Chanhyuk dalam konser intim penuh warna di The Kasablanka Hall.',
    tiers: [
      { id: 'bronze', name: 'Bronze Seat', price: 1350000, stock: 100, benefit: 'Kursi bernomor area Bronze' },
      { id: 'gold-akmu', name: 'Gold Seat', price: 2150000, stock: 45, benefit: 'Kursi bernomor dekat panggung' },
      { id: 'vip-akmu', name: 'Wonderland VIP', price: 3100000, stock: 18, benefit: 'Baris depan & souvenir eksklusif AKMU' },
    ],
  },
  {
    id: 'enhypen-world-tour-jis',
    title: 'ENHYPEN World Tour: Dark Blood Eclipse',
    artist: 'ENHYPEN',
    genre: 'K-Pop',
    city: 'Jakarta',
    venue: 'Jakarta International Stadium (JIS), Jakarta',
    date: '2027-02-20',
    endDate: '2027-02-21',
    time: '19:00 WIB',
    status: 'On Sale',
    featured: true,
    accent: 'from-red-600 via-rose-700 to-slate-900',
    tagColor: 'bg-red-500/20 text-red-300 border-red-500/40',
    description:
      'ENHYPEN menyapa ENGENE Indonesia di JIS dengan konsep panggung dramatis, koreografi tajam, dan deretan lagu favorit penggemar.',
    tiers: [
      { id: 'cat-2-en', name: 'CAT 2 Seating', price: 2250000, stock: 130, benefit: 'Kursi bernomor tribun' },
      { id: 'cat-1-en', name: 'CAT 1 Seating', price: 3450000, stock: 55, benefit: 'Kursi bernomor strategis' },
      { id: 'vip-en', name: 'ENGENE VIP Package', price: 4850000, stock: 22, benefit: 'Akses soundcheck & VIP lanyard' },
    ],
  },
  {
    id: 'westlife-anniversary-gbk',
    title: 'Westlife Anniversary World Tour',
    artist: 'Westlife',
    genre: 'Pop & Ballad',
    city: 'Jakarta',
    venue: 'Gelora Bung Karno (GBK) Madya, Jakarta',
    date: '2027-03-06',
    endDate: '2027-03-06',
    time: '20:00 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-indigo-500 via-blue-600 to-cyan-500',
    tagColor: 'bg-indigo-500/20 text-indigo-300 border-indigo-500/40',
    description:
      'Bernostalgia bersama Westlife merayakan perjalanan panjang lagu-lagu pop balada legendaris seperti Flying Without Wings, Swear It Again, dan You Raise Me Up.',
    tiers: [
      { id: 'festival-wl', name: 'Festival Westlife', price: 1250000, stock: 190, benefit: 'Akses area festival' },
      { id: 'platinum-wl', name: 'Platinum Seat', price: 2850000, stock: 40, benefit: 'Kursi bernomor kelas Platinum' },
    ],
  },
  {
    id: 'nancy-ajram-istora-senayan',
    title: 'Nancy Ajram Live in Jakarta',
    artist: 'Nancy Ajram',
    genre: 'Pop & Arabic Pop',
    city: 'Jakarta',
    venue: 'Istora Senayan, Jakarta',
    date: '2027-03-14',
    endDate: '2027-03-14',
    time: '20:00 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-pink-500 via-rose-500 to-amber-400',
    tagColor: 'bg-pink-500/20 text-pink-300 border-pink-500/40',
    description:
      'Bintang pop asal Lebanon Nancy Ajram tampil memukau di Istora Senayan Jakarta dengan iringan live band dan nuansa musik Timur Tengah yang hangat.',
    tiers: [
      { id: 'silver-na', name: 'Silver Tribune', price: 1150000, stock: 140, benefit: 'Kursi tribun bernomor' },
      { id: 'gold-na', name: 'Gold Tribune', price: 2100000, stock: 65, benefit: 'Kursi tribun premium' },
      { id: 'vvip-na', name: 'VVIP Royal', price: 3750000, stock: 15, benefit: 'Baris depan & jamuan eksklusif' },
    ],
  },
  {
    id: 'maroon-5-asia-tour-jis',
    title: 'Maroon 5 Asia Tour in Jakarta',
    artist: 'Maroon 5',
    genre: 'Pop & Rock',
    city: 'Jakarta',
    venue: 'Jakarta International Stadium (JIS), Jakarta',
    date: '2027-03-27',
    endDate: '2027-03-27',
    time: '20:00 WIB',
    status: 'Almost Sold Out',
    featured: true,
    accent: 'from-red-600 via-fuchsia-600 to-amber-500',
    tagColor: 'bg-fuchsia-500/20 text-fuchsia-300 border-fuchsia-500/40',
    description:
      'Adam Levine dan Maroon 5 kembali ke Jakarta membawa deretan mega-hits global seperti Sugar, Moves Like Jagger, Memories, dan Maps ke panggung JIS.',
    tiers: [
      { id: 'ga-m5', name: 'Festival GA', price: 1850000, stock: 160, benefit: 'Akses lantai festival utama' },
      { id: 'cat-1-m5', name: 'CAT 1 Seating', price: 3650000, stock: 38, benefit: 'Kursi bernomor pandangan terbaik' },
      { id: 'vip-m5', name: 'VIP Maroon Package', price: 5250000, stock: 14, benefit: 'Akses early entry & merchandise resmi' },
    ],
  },
  {
    id: 'ramadan-berdendang-vol-3',
    title: 'Ramadan Berdendang Vol. 3',
    artist: 'Hindia, .Feast, Pamungkas & Raissa Anggiani',
    genre: 'Indie & Pop',
    city: 'Jakarta',
    venue: 'Stadium Soemantri, Jakarta',
    date: '2027-04-03',
    endDate: '2027-04-04',
    time: '16:30 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-emerald-500 via-lime-600 to-teal-700',
    tagColor: 'bg-emerald-500/20 text-emerald-300 border-emerald-500/40',
    description:
      'Konser sore hingga malam penuh kehangatan di bulan Ramadan dengan sajian musik alternatif, indie, dan pop favorit anak muda di Stadium Soemantri.',
    tiers: [
      { id: 'early-rb', name: 'Regular Pass', price: 295000, stock: 280, benefit: 'Akses area konser 1 hari' },
      { id: 'vip-rb', name: 'VIP Berdendang Pass', price: 590000, stock: 70, benefit: 'Jalur masuk cepat & area tribun nyaman' },
    ],
  },
  {
    id: 'txt-world-tour-jakarta',
    title: 'TOMORROW X TOGETHER (TXT) World Tour in Jakarta',
    artist: 'TOMORROW X TOGETHER',
    genre: 'K-Pop',
    city: 'Jakarta',
    venue: 'ICE BSD City Hall 5-6, Tangerang',
    date: '2027-04-17',
    endDate: '2027-04-18',
    time: '19:00 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-cyan-400 via-sky-500 to-indigo-600',
    tagColor: 'bg-cyan-500/20 text-cyan-300 border-cyan-500/40',
    description:
      'TOMORROW X TOGETHER siap menyapa MOA Indonesia dengan panggung penuh cerita, performa live enerjik, dan visual memukau di ICE BSD.',
    tiers: [
      { id: 'cat-2-txt', name: 'CAT 2 Seating', price: 2200000, stock: 125, benefit: 'Kursi bernomor hall ICE BSD' },
      { id: 'vip-txt', name: 'MOA VIP Package', price: 4350000, stock: 25, benefit: 'Soundcheck access & lanyard eksklusif' },
    ],
  },
  {
    id: 'the-script-man-in-the-arena',
    title: 'The Script: Man in the Arena Tour',
    artist: 'The Script',
    genre: 'Pop & Rock',
    city: 'Jakarta',
    venue: 'Indonesia Arena, GBK Senayan, Jakarta',
    date: '2027-04-26',
    endDate: '2027-04-26',
    time: '20:00 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-amber-500 via-red-600 to-purple-700',
    tagColor: 'bg-amber-500/20 text-amber-300 border-amber-500/40',
    description:
      'Band pop-rock asal Irlandia The Script membawa tur Man in the Arena ke Indonesia Arena dengan sing-along anthems seperti Hall of Fame, Breakeven, dan The Man Who Can’t Be Moved.',
    tiers: [
      { id: 'fest-ts', name: 'Festival Arena', price: 1350000, stock: 175, benefit: 'Akses lantai Indonesia Arena' },
      { id: 'gold-ts', name: 'Gold Seat', price: 2550000, stock: 60, benefit: 'Kursi bernomor tingkat bawah' },
      { id: 'vip-ts', name: 'Arena VIP', price: 3900000, stock: 19, benefit: 'Akses lounge & merchandise resmi' },
    ],
  },
  {
    id: 'euphoria-life-festival-bandung',
    title: 'Euphoria Life Festival',
    artist: 'Juicy Luicy, Bernadya, Nadin Amizah & Guests',
    genre: 'Pop & Indie',
    city: 'Bandung',
    venue: 'Graha Manggala Siliwangi, Bandung',
    date: '2027-05-08',
    endDate: '2027-05-09',
    time: '15:30 WIB',
    status: 'On Sale',
    featured: false,
    accent: 'from-fuchsia-500 via-rose-500 to-amber-500',
    tagColor: 'bg-pink-500/20 text-pink-300 border-pink-500/40',
    description:
      'Festival musik penuh emosi dan euforia di Bandung yang menyatukan lirik jujur, melodi menyentuh, dan atmosfer akhir pekan yang tak terlupakan.',
    tiers: [
      { id: 'ga-elf', name: 'GA Pass', price: 325000, stock: 240, benefit: 'Akses area festival 1 hari' },
      { id: 'vip-elf', name: 'Euphoria VIP', price: 675000, stock: 65, benefit: 'Jalur cepat & area khusus dekat panggung' },
    ],
  },
  {
    id: 'iu-world-tour-jis-2027',
    title: 'IU World Tour Concert: H.E.R. Encore',
    artist: 'IU (Lee Ji-eun)',
    genre: 'K-Pop & Ballad',
    city: 'Jakarta',
    venue: 'Jakarta International Stadium (JIS), Jakarta',
    date: '2027-05-22',
    endDate: '2027-05-23',
    time: '19:00 WIB',
    status: 'On Sale',
    featured: true,
    accent: 'from-rose-400 via-pink-500 to-purple-600',
    tagColor: 'bg-rose-500/20 text-rose-300 border-rose-500/40',
    description:
      'Penyanyi dan penulis lagu ikonik IU menghadirkan konser spektakuler dengan live orchestra, aransemen menawan, dan penampilan spesial untuk UAENA Indonesia.',
    tiers: [
      { id: 'cat-2-iu', name: 'CAT 2 Seating', price: 2400000, stock: 110, benefit: 'Kursi bernomor tribun' },
      { id: 'cat-1-iu', name: 'CAT 1 Seating', price: 3750000, stock: 42, benefit: 'Kursi bernomor strategis' },
      { id: 'uaena-vip', name: 'UAENA VIP Package', price: 5100000, stock: 15, benefit: 'Soundcheck & gift box resmi UAENA' },
    ],
  },
];

// Data profil member
const INITIAL_MEMBERS = [
  {
    id: 'MBR-8841',
    name: 'Nadia Kusuma',
    email: 'nadia.kusuma@mail.id',
    phone: '+62 812-8890-4412',
    city: 'Jakarta',
    tier: 'VIP Pass', // Silver, Gold, VIP Pass
    points: 4850,
    discountRate: 0.12, // 12%
    status: 'Active',
    wishlist: ['bts-world-tour-2026-jkt', 'iu-world-tour-jis-2027'],
  },
  {
    id: 'MBR-9102',
    name: 'Raka Pratama',
    email: 'raka.pratama@mail.id',
    phone: '+62 857-3321-9081',
    city: 'Bandung',
    tier: 'Gold',
    points: 2150,
    discountRate: 0.07, // 7%
    status: 'Active',
    wishlist: ['kickfest-bandung-2026', 'euphoria-life-festival-bandung'],
  },
  {
    id: 'MBR-7730',
    name: 'Siti Rahmawati',
    email: 'siti.rahma@mail.id',
    phone: '+62 813-9004-7721',
    city: 'Surabaya',
    tier: 'Silver',
    points: 650,
    discountRate: 0.03, // 3%
    status: 'Active',
    wishlist: ['nflying-live-surabaya-jkt'],
  },
];

// E-ticket awal
const INITIAL_BOOKINGS = [
  {
    id: 'TIX-STG-2026-9041',
    concertId: 'iwan-ebiet-premiere-soul-8',
    concertTitle: 'Konser Iwan Fals & Ebiet G. Ade - The Premiere Soul 8',
    artist: 'Iwan Fals & Ebiet G. Ade',
    venue: 'The Kasablanka Hall, Jakarta',
    city: 'Jakarta',
    date: '2026-12-22',
    time: '20:00 WIB',
    tierName: 'Gold Seating',
    qty: 2,
    unitPrice: 1450000,
    discountAmount: 348000,
    totalPaid: 2552000,
    memberId: 'MBR-8841',
    memberName: 'Nadia Kusuma',
    paymentMethod: 'QRIS Instan',
    status: 'Confirmed',
    createdAt: '2026-12-02 14:20',
    qrCodeValue: 'STAGEID|TIX-STG-2026-9041|MBR-8841|GOLD-2X',
  },
  {
    id: 'TIX-STG-2026-9188',
    concertId: 'dwp-2026',
    concertTitle: 'Djakarta Warehouse Project 2026',
    artist: 'Various International & Local DJs',
    venue: 'JIEXPO Kemayoran, Jakarta',
    city: 'Jakarta',
    date: '2026-12-11',
    time: '17:00 WIB',
    tierName: 'VIP 3-Day Pass',
    qty: 1,
    unitPrice: 4200000,
    discountAmount: 294000,
    totalPaid: 3906000,
    memberId: 'MBR-9102',
    memberName: 'Raka Pratama',
    paymentMethod: 'Virtual Account BCA',
    status: 'Confirmed',
    createdAt: '2026-12-05 19:05',
    qrCodeValue: 'STAGEID|TIX-STG-2026-9188|MBR-9102|VIP3D-1X',
  },
];

const CITIES = ['Semua Kota', 'Jakarta', 'Tangerang', 'Bandung', 'Surabaya', 'Yogyakarta'];
const GENRES = ['Semua Genre', 'K-Pop', 'Pop & Rock', 'Indie & Rock', 'EDM & Festival', 'Folk & Legenda', 'Pop & Soul'];

const TIER_BENEFITS = {
  Silver: {
    label: 'Silver Member',
    discount: 0.03,
    discountText: 'Diskon 3%',
    badge: 'bg-slate-500/20 text-slate-200 border-slate-400/30',
    nextTier: 'Gold (1.500 poin)',
  },
  Gold: {
    label: 'Gold Member',
    discount: 0.07,
    discountText: 'Diskon 7%',
    badge: 'bg-amber-500/20 text-amber-300 border-amber-400/40',
    nextTier: 'VIP Pass (3.500 poin)',
  },
  'VIP Pass': {
    label: 'VIP Pass Holder',
    discount: 0.12,
    discountText: 'Diskon 12% + Fast Track',
    badge: 'bg-gradient-to-r from-fuchsia-500/30 to-amber-400/30 text-amber-200 border-amber-300/50',
    nextTier: 'Tier Maksimal',
  },
};

export function App() {
  // Navigasi utama di dalam ponsel: 'home' | 'tickets' | 'member' | 'admin'
  const [activeTab, setActiveTab] = useState('home');

  // Data utama aplikasi
  const [concerts, setConcerts] = useState(INITIAL_CONCERTS);
  const [members, setMembers] = useState(INITIAL_MEMBERS);
  const [activeMemberId, setActiveMemberId] = useState('MBR-8841');
  const [bookings, setBookings] = useState(INITIAL_BOOKINGS);

  // Filter & pencarian konser
  const [searchQuery, setSearchQuery] = useState('');
  const [selectedCity, setSelectedCity] = useState('Semua Kota');
  const [selectedGenre, setSelectedGenre] = useState('Semua Genre');
  const [showFilters, setShowFilters] = useState(false);

  // Modal Detail & Checkout Konser
  const [selectedConcertId, setSelectedConcertId] = useState(null);
  const [selectedTierId, setSelectedTierId] = useState(null);
  const [ticketQty, setTicketQty] = useState(1);
  const [promoCode, setPromoCode] = useState('');
  const [appliedPromo, setAppliedPromo] = useState(null);
  const [paymentMethod, setPaymentMethod] = useState('QRIS Instan');
  const [checkoutSuccessBooking, setCheckoutSuccessBooking] = useState(null);

  // Modal E-Ticket QR
  const [activeQrTicket, setActiveQrTicket] = useState(null);

  // Toast / Notifikasi in-app (tanpa alert())
  const [toast, setToast] = useState(null);

  // State Admin Panel
  const [adminSection, setAdminSection] = useState('overview'); // 'overview' | 'events' | 'members' | 'orders'
  const [editingConcertId, setEditingConcertId] = useState(null);
  const [showAddConcertForm, setShowAddConcertForm] = useState(false);
  const [newConcertForm, setNewConcertForm] = useState({
    title: '',
    artist: '',
    genre: 'Pop & Rock',
    city: 'Yogyakarta',
    venue: 'Stadion Kridosono, Yogyakarta',
    date: '2027-05-15',
    time: '19:30 WIB',
    tierName: 'Festival Pass',
    tierPrice: 650000,
    tierStock: 150,
    description: 'Konser spesial di Yogyakarta dengan tata suara modern dan atmosfer hangat.',
  });

  // State Member Profile Edit / Switch
  const [showMemberSwitcher, setShowMemberSwitcher] = useState(false);
  const [memberSubTab, setMemberSubTab] = useState('overview'); // 'overview' | 'wishlist' | 'history'

  const triggerToast = (message, type = 'success') => {
    setToast({ message, type });
  };

  useEffect(() => {
    if (!toast) return;
    const timer = setTimeout(() => setToast(null), 3200);
    return () => clearTimeout(timer);
  }, [toast]);

  const currentMember = useMemo(() => {
    return members.find((m) => m.id === activeMemberId) || members[0];
  }, [members, activeMemberId]);

  const selectedConcert = useMemo(() => {
    return concerts.find((c) => c.id === selectedConcertId) || null;
  }, [concerts, selectedConcertId]);

  const selectedTier = useMemo(() => {
    if (!selectedConcert) return null;
    return selectedConcert.tiers.find((t) => t.id === selectedTierId) || selectedConcert.tiers[0] || null;
  }, [selectedConcert, selectedTierId]);

  // Buka detail konser
  const openConcertDetail = (concert) => {
    setSelectedConcertId(concert.id);
    const firstAvailable = concert.tiers.find((t) => t.stock > 0) || concert.tiers[0];
    setSelectedTierId(firstAvailable ? firstAvailable.id : null);
    setTicketQty(1);
    setPromoCode('');
    setAppliedPromo(null);
    setCheckoutSuccessBooking(null);
  };

  // Toggle Wishlist member
  const toggleWishlist = (concertId, e) => {
    if (e) e.stopPropagation();
    setMembers((prev) =>
      prev.map((m) => {
        if (m.id !== currentMember.id) return m;
        const exists = m.wishlist.includes(concertId);
        const updatedWishlist = exists
          ? m.wishlist.filter((id) => id !== concertId)
          : [...m.wishlist, concertId];
        triggerToast(
          exists ? 'Dihapus dari Wishlist konser' : 'Ditambahkan ke Wishlist konser',
          'info'
        );
        return { ...m, wishlist: updatedWishlist };
      })
    );
  };

  // Terapkan kode promo
  const handleApplyPromo = () => {
    const clean = promoCode.trim().toUpperCase();
    if (!clean) {
      triggerToast('Masukkan kode promo terlebih dahulu', 'error');
      return;
    }
    if (clean === 'STAGE10') {
      setAppliedPromo({ code: 'STAGE10', rate: 0.1, label: 'Diskon Promo 10%' });
      triggerToast('Kode promo STAGE10 berhasil diterapkan!');
    } else if (clean === 'INDO2027') {
      setAppliedPromo({ code: 'INDO2027', rate: 0.15, label: 'Promo Konser 2027 (15%)' });
      triggerToast('Kode promo INDO2027 berhasil diterapkan!');
    } else {
      triggerToast('Kode promo tidak valid (Coba: STAGE10 atau INDO2027)', 'error');
    }
  };

  // Kalkulasi harga checkout
  const priceSummary = useMemo(() => {
    if (!selectedTier) {
      return { subtotal: 0, memberDiscount: 0, promoDiscount: 0, adminFee: 0, total: 0, earnedPoints: 0 };
    }
    const subtotal = selectedTier.price * ticketQty;
    const memberRate = TIER_BENEFITS[currentMember.tier]?.discount || 0;
    const memberDiscount = Math.round(subtotal * memberRate);
    const promoDiscount = appliedPromo ? Math.round(subtotal * appliedPromo.rate) : 0;
    const adminFee = Math.round(subtotal * 0.025); // 2.5% biaya layanan
    const total = Math.max(0, subtotal - memberDiscount - promoDiscount + adminFee);
    const earnedPoints = Math.round(total / 10000);
    return { subtotal, memberDiscount, promoDiscount, adminFee, total, earnedPoints };
  }, [selectedTier, ticketQty, currentMember, appliedPromo]);

  // Proses pembayaran tiket (instant simulated checkout)
  const handleCheckout = () => {
    if (!selectedConcert || !selectedTier) return;
    if (selectedConcert.status === 'Sold Out' || selectedTier.stock < ticketQty) {
      triggerToast('Stok tiket tidak mencukupi untuk jumlah yang dipilih', 'error');
      return;
    }

    const bookingId = `TIX-STG-2027-${Math.floor(1000 + Math.random() * 9000)}`;
    const nowStr = new Date().toISOString().slice(0, 16).replace('T', ' ');

    const newBooking = {
      id: bookingId,
      concertId: selectedConcert.id,
      concertTitle: selectedConcert.title,
      artist: selectedConcert.artist,
      venue: selectedConcert.venue,
      city: selectedConcert.city,
      date: selectedConcert.date,
      time: selectedConcert.time,
      tierName: selectedTier.name,
      qty: ticketQty,
      unitPrice: selectedTier.price,
      discountAmount: priceSummary.memberDiscount + priceSummary.promoDiscount,
      totalPaid: priceSummary.total,
      memberId: currentMember.id,
      memberName: currentMember.name,
      paymentMethod,
      status: 'Confirmed',
      createdAt: nowStr,
      qrCodeValue: `STAGEID|${bookingId}|${currentMember.id}|${ticketQty}X`,
    };

    // Kurangi stok tiket konser
    setConcerts((prev) =>
      prev.map((c) => {
        if (c.id !== selectedConcert.id) return c;
        const updatedTiers = c.tiers.map((t) =>
          t.id === selectedTier.id ? { ...t, stock: Math.max(0, t.stock - ticketQty) } : t
        );
        const totalRemaining = updatedTiers.reduce((acc, item) => acc + item.stock, 0);
        return {
          ...c,
          tiers: updatedTiers,
          status: totalRemaining === 0 ? 'Sold Out' : c.status,
        };
      })
    );

    // Tambah poin member & otomatis naik tier jika poin mencukupi
    setMembers((prev) =>
      prev.map((m) => {
        if (m.id !== currentMember.id) return m;
        const newPoints = m.points + priceSummary.earnedPoints;
        let nextTier = m.tier;
        if (newPoints >= 3500) nextTier = 'VIP Pass';
        else if (newPoints >= 1500 && m.tier === 'Silver') nextTier = 'Gold';
        return {
          ...m,
          points: newPoints,
          tier: nextTier,
          discountRate: TIER_BENEFITS[nextTier].discount,
        };
      })
    );

    setBookings((prev) => [newBooking, ...prev]);
    setCheckoutSuccessBooking(newBooking);
    triggerToast(`E-Ticket ${bookingId} berhasil diterbitkan!`);
  };

  // Filter daftar konser
  const filteredConcerts = useMemo(() => {
    return concerts.filter((c) => {
      const matchCity = selectedCity === 'Semua Kota' || c.city === selectedCity;
      const matchGenre = selectedGenre === 'Semua Genre' || c.genre === selectedGenre;
      const q = searchQuery.trim().toLowerCase();
      const matchQuery =
        !q ||
        c.title.toLowerCase().includes(q) ||
        c.artist.toLowerCase().includes(q) ||
        c.venue.toLowerCase().includes(q) ||
        c.city.toLowerCase().includes(q);
      return matchCity && matchGenre && matchQuery;
    });
  }, [concerts, selectedCity, selectedGenre, searchQuery]);

  // E-ticket milik member aktif
  const myTickets = useMemo(() => {
    return bookings.filter((b) => b.memberId === currentMember.id);
  }, [bookings, currentMember]);

  // Wishlist konser milik member aktif
  const myWishlistConcerts = useMemo(() => {
    return concerts.filter((c) => currentMember.wishlist.includes(c.id));
  }, [concerts, currentMember]);

  // Metrik Admin Panel
  const adminStats = useMemo(() => {
    const totalRevenue = bookings.reduce((sum, b) => sum + (b.status !== 'Cancelled' ? b.totalPaid : 0), 0);
    const totalTicketsSold = bookings.reduce((sum, b) => sum + (b.status !== 'Cancelled' ? b.qty : 0), 0);
    const activeEventsCount = concerts.filter((c) => c.status !== 'Sold Out').length;
    return {
      totalRevenue,
      totalTicketsSold,
      activeEventsCount,
      totalMembers: members.length,
    };
  }, [bookings, concerts, members]);

  // Admin: Tambah konser baru
  const handleAddConcert = (e) => {
    e.preventDefault();
    if (!newConcertForm.title.trim() || !newConcertForm.artist.trim()) {
      triggerToast('Judul dan nama artis wajib diisi', 'error');
      return;
    }
    const id = `${newConcertForm.title.toLowerCase().replace(/[^a-z0-9]+/g, '-')}-${Date.now().toString().slice(-4)}`;
    const created = {
      id,
      title: newConcertForm.title.trim(),
      artist: newConcertForm.artist.trim(),
      genre: newConcertForm.genre,
      city: newConcertForm.city,
      venue: newConcertForm.venue.trim() || `Venue ${newConcertForm.city}`,
      date: newConcertForm.date,
      endDate: newConcertForm.date,
      time: newConcertForm.time || '19:30 WIB',
      status: 'On Sale',
      featured: true,
      accent: 'from-cyan-500 via-indigo-600 to-fuchsia-600',
      tagColor: 'bg-cyan-500/20 text-cyan-300 border-cyan-500/40',
      description: newConcertForm.description.trim(),
      tiers: [
        {
          id: `tier-${Date.now()}`,
          name: newConcertForm.tierName || 'Regular Pass',
          price: Number(newConcertForm.tierPrice) || 500000,
          stock: Number(newConcertForm.tierStock) || 100,
          benefit: 'Akses resmi konser sesuai kategori tiket',
        },
      ],
    };
    setConcerts((prev) => [created, ...prev]);
    setShowAddConcertForm(false);
    setNewConcertForm({
      title: '',
      artist: '',
      genre: 'Pop & Rock',
      city: 'Yogyakarta',
      venue: 'Stadion Kridosono, Yogyakarta',
      date: '2027-05-15',
      time: '19:30 WIB',
      tierName: 'Festival Pass',
      tierPrice: 650000,
      tierStock: 150,
      description: 'Konser spesial di Yogyakarta dengan tata suara modern dan atmosfer hangat.',
    });
    triggerToast('Konser baru berhasil ditambahkan ke katalog!');
  };

  // Admin: Update harga & stok tier pertama
  const handleQuickUpdateTier = (concertId, newPrice, newStock) => {
    setConcerts((prev) =>
      prev.map((c) => {
        if (c.id !== concertId) return c;
        const updatedTiers = c.tiers.map((t, idx) =>
          idx === 0
            ? {
                ...t,
                price: Math.max(50000, Number(newPrice) || t.price),
                stock: Math.max(0, Number(newStock) ?? t.stock),
              }
            : t
        );
        const totalStock = updatedTiers.reduce((a, b) => a + b.stock, 0);
        return {
          ...c,
          tiers: updatedTiers,
          status: totalStock === 0 ? 'Sold Out' : c.status === 'Sold Out' ? 'On Sale' : c.status,
        };
      })
    );
    setEditingConcertId(null);
    triggerToast('Harga dan stok tiket diperbarui');
  };

  // Admin: Ganti status konser
  const handleCycleConcertStatus = (concertId) => {
    const order = ['On Sale', 'Almost Sold Out', 'Sold Out'];
    setConcerts((prev) =>
      prev.map((c) => {
        if (c.id !== concertId) return c;
        const nextIdx = (order.indexOf(c.status) + 1) % order.length;
        return { ...c, status: order[nextIdx] };
      })
    );
    triggerToast('Status penjualan konser diperbarui');
  };

  // Admin: Hapus konser
  const handleDeleteConcert = (concertId) => {
    setConcerts((prev) => prev.filter((c) => c.id !== concertId));
    triggerToast('Konser dihapus dari katalog', 'info');
  };

  // Admin: Ubah tier member
  const handleChangeMemberTier = (memberId, nextTier) => {
    setMembers((prev) =>
      prev.map((m) =>
        m.id === memberId
          ? { ...m, tier: nextTier, discountRate: TIER_BENEFITS[nextTier].discount }
          : m
      )
    );
    triggerToast(`Tier member ${memberId} diubah menjadi ${nextTier}`);
  };

  // Admin: Batalkan / Konfirmasi booking
  const handleToggleBookingStatus = (bookingId) => {
    setBookings((prev) =>
      prev.map((b) =>
        b.id === bookingId
          ? { ...b, status: b.status === 'Confirmed' ? 'Cancelled' : 'Confirmed' }
          : b
      )
    );
    triggerToast('Status pesanan tiket diperbarui');
  };

  return (
    <div className="min-h-screen w-full bg-[#070812] text-slate-100 flex flex-col items-center justify-center p-0 sm:p-4 md:p-6 selection:bg-fuchsia-500 selection:text-white relative overflow-x-hidden">
      {/* Ambient neon background glow di layar desktop */}
      <div className="pointer-events-none fixed inset-0 overflow-hidden">
        <div className="absolute -top-32 -left-24 w-96 h-96 bg-fuchsia-600/20 rounded-full blur-[120px]" />
        <div className="absolute top-1/3 -right-24 w-96 h-96 bg-cyan-500/20 rounded-full blur-[130px]" />
        <div className="absolute -bottom-32 left-1/3 w-96 h-96 bg-indigo-600/20 rounded-full blur-[120px]" />
      </div>

      {/* Info header kecil di atas frame ponsel pada desktop */}
      <div className="hidden sm:flex items-center justify-between w-full max-w-[430px] mb-3 px-2 text-xs text-slate-400 z-10">
        <div className="flex items-center gap-2">
          <span className="inline-flex h-2 w-2 rounded-full bg-emerald-400 animate-pulse" />
          <span>STAGE.ID Mobile Canvas • Des 2026 – Mei 2027</span>
        </div>
        <span className="text-fuchsia-300 font-medium">{concerts.length} Konser Aktif</span>
      </div>

      {/* Mobile Phone Frame Container */}
      <div className="relative w-full sm:w-[420px] h-screen sm:h-[820px] max-h-screen sm:max-h-[92vh] bg-[#0c0e1d] sm:rounded-[44px] sm:border-[6px] sm:border-slate-800/90 shadow-[0_25px_90px_rgba(0,0,0,0.85)] flex flex-col overflow-hidden z-10">
        {/* Top Notch / Status Bar */}
        <div className="shrink-0 bg-[#0c0e1d]/95 backdrop-blur-md border-b border-white/5 px-4 pt-2.5 pb-2 flex items-center justify-between text-[11px] text-slate-400 select-none">
          <div className="flex items-center gap-1.5 font-semibold text-slate-200">
            <Smartphone className="w-3.5 h-3.5 text-fuchsia-400" />
            <span>STAGE.ID</span>
          </div>
          <div className="hidden sm:block w-24 h-4 bg-black rounded-full border border-white/10" />
          <div className="flex items-center gap-1.5">
            <span className="px-1.5 py-0.5 rounded bg-white/5 text-slate-300 font-medium">
              {currentMember.tier}
            </span>
          </div>
        </div>

        {/* Toast Notification */}
        {toast && (
          <div
            className={`absolute top-12 left-3 right-3 z-50 px-3.5 py-2.5 rounded-2xl border backdrop-blur-xl shadow-xl flex items-center gap-2.5 text-xs font-medium transition-all ${
              toast.type === 'error'
                ? 'bg-rose-950/90 border-rose-500/40 text-rose-200'
                : toast.type === 'info'
                ? 'bg-indigo-950/90 border-indigo-400/40 text-indigo-200'
                : 'bg-emerald-950/90 border-emerald-400/40 text-emerald-200'
            }`}
          >
            {toast.type === 'error' ? (
              <AlertCircle className="w-4 h-4 shrink-0 text-rose-400" />
            ) : (
              <CheckCircle2 className="w-4 h-4 shrink-0 text-emerald-400" />
            )}
            <span className="flex-1 leading-snug">{toast.message}</span>
            <button
              onClick={() => setToast(null)}
              className="p-0.5 hover:bg-white/10 rounded-lg"
              aria-label="Tutup notifikasi"
            >
              <X className="w-3.5 h-3.5" />
            </button>
          </div>
        )}

        {/* Main Scrollable Viewport */}
        <div className="flex-1 overflow-y-auto overflow-x-hidden pb-20 scroll-smooth">
          {/* ==================== TAB 1: BERANDA / KATALOG KONSER ==================== */}
          {activeTab === 'home' && (
            <div className="px-4 pt-3 space-y-4">
              {/* Top App Header */}
              <div className="flex items-center justify-between">
                <div>
                  <div className="flex items-center gap-1.5">
                    <span className="text-lg font-extrabold tracking-tight bg-gradient-to-r from-fuchsia-400 via-purple-300 to-cyan-300 bg-clip-text text-transparent">
                      STAGE.ID
                    </span>
                    <span className="text-[10px] font-bold px-2 py-0.5 rounded-full bg-fuchsia-500/20 text-fuchsia-300 border border-fuchsia-500/30">
                      LIVE ID
                    </span>
                  </div>
                  <p className="text-[11px] text-slate-400">
                    Halo, <span className="text-slate-200 font-semibold">{currentMember.name}</span> •{' '}
                    <span className="text-amber-300">{currentMember.points.toLocaleString('id-ID')} pts</span>
                  </p>
                </div>

                <button
                  onClick={() => setActiveTab('member')}
                  className="flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 transition text-xs"
                >
                  <Award className="w-3.5 h-3.5 text-amber-400" />
                  <span className="font-medium text-slate-200">{currentMember.tier}</span>
                </button>
              </div>

              {/* Search Bar + Filter Toggle */}
              <div className="flex items-center gap-2">
                <div className="relative flex-1">
                  <Search className="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2" />
                  <input
                    type="text"
                    value={searchQuery}
                    onChange={(e) => setSearchQuery(e.target.value)}
                    placeholder="Cari artis, konser, venue, kota..."
                    className="w-full pl-9 pr-8 py-2.5 rounded-2xl bg-[#14182e] border border-white/10 focus:border-fuchsia-500/60 focus:outline-none text-xs text-slate-100 placeholder:text-slate-500"
                  />
                  {searchQuery && (
                    <button
                      onClick={() => setSearchQuery('')}
                      className="absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white"
                      aria-label="Bersihkan pencarian"
                    >
                      <X className="w-3.5 h-3.5" />
                    </button>
                  )}
                </div>
                <button
                  onClick={() => setShowFilters((prev) => !prev)}
                  className={`p-2.5 rounded-2xl border transition ${
                    showFilters || selectedGenre !== 'Semua Genre'
                      ? 'bg-fuchsia-500/20 border-fuchsia-400/50 text-fuchsia-300'
                      : 'bg-[#14182e] border-white/10 text-slate-300 hover:bg-white/5'
                  }`}
                  aria-label="Filter genre"
                >
                  <SlidersHorizontal className="w-4 h-4" />
                </button>
              </div>

              {/* City Filter Chips */}
              <div className="flex items-center gap-1.5 overflow-x-auto pb-1 no-scrollbar">
                {CITIES.map((city) => {
                  const active = selectedCity === city;
                  return (
                    <button
                      key={city}
                      onClick={() => setSelectedCity(city)}
                      className={`shrink-0 px-3 py-1.5 rounded-full text-[11px] font-semibold transition border ${
                        active
                          ? 'bg-gradient-to-r from-fuchsia-600 to-purple-600 text-white border-fuchsia-400/40 shadow-md shadow-fuchsia-600/25'
                          : 'bg-[#14182e] text-slate-400 border-white/10 hover:text-slate-200'
                      }`}
                    >
                      {city}
                    </button>
                  );
                })}
              </div>

              {/* Genre Filter Expandable */}
              {(showFilters || selectedGenre !== 'Semua Genre') && (
                <div className="p-2.5 rounded-2xl bg-[#14182e]/90 border border-white/10 space-y-2">
                  <div className="flex items-center justify-between text-[11px] text-slate-400">
                    <span className="font-semibold text-slate-300 flex items-center gap-1">
                      <Music className="w-3.5 h-3.5 text-cyan-400" /> Filter Genre Musik
                    </span>
                    {selectedGenre !== 'Semua Genre' && (
                      <button
                        onClick={() => setSelectedGenre('Semua Genre')}
                        className="text-fuchsia-300 hover:underline"
                      >
                        Reset
                      </button>
                    )}
                  </div>
                  <div className="flex flex-wrap gap-1.5">
                    {GENRES.map((genre) => {
                      const active = selectedGenre === genre;
                      return (
                        <button
                          key={genre}
                          onClick={() => setSelectedGenre(genre)}
                          className={`px-2.5 py-1 rounded-xl text-[11px] font-medium border transition ${
                            active
                              ? 'bg-cyan-500/20 text-cyan-300 border-cyan-400/50'
                              : 'bg-white/5 text-slate-400 border-white/5 hover:text-slate-200'
                          }`}
                        >
                          {genre}
                        </button>
                      );
                    })}
                  </div>
                </div>
              )}

              {/* Highlight / Featured Carousel Strip */}
              {!searchQuery && selectedCity === 'Semua Kota' && selectedGenre === 'Semua Genre' && (
                <div className="space-y-2">
                  <div className="flex items-center justify-between">
                    <h2 className="text-xs font-bold uppercase tracking-wider text-slate-300 flex items-center gap-1.5">
                      <Sparkles className="w-3.5 h-3.5 text-amber-400" /> Highlight Konser Besar
                    </h2>
                    <span className="text-[10px] text-slate-400">Geser →</span>
                  </div>
                  <div className="flex gap-3 overflow-x-auto pb-2 snap-x">
                    {concerts
                      .filter((c) => c.featured)
                      .map((feat) => {
                        const minPrice = Math.min(...feat.tiers.map((t) => t.price));
                        const isSaved = currentMember.wishlist.includes(feat.id);
                        return (
                          <div
                            key={feat.id}
                            onClick={() => openConcertDetail(feat)}
                            className={`snap-start shrink-0 w-[285px] rounded-3xl p-3.5 bg-gradient-to-br ${feat.accent} relative overflow-hidden cursor-pointer shadow-lg group`}
                          >
                            <div className="absolute inset-0 bg-slate-950/45 group-hover:bg-slate-950/35 transition" />
                            <div className="relative z-10 flex flex-col justify-between h-36">
                              <div className="flex items-start justify-between gap-2">
                                <span className="px-2 py-0.5 rounded-full text-[10px] font-bold bg-black/45 backdrop-blur-md text-white border border-white/15">
                                  {feat.city} • {formatDateID(feat.date)}
                                </span>
                                <button
                                  onClick={(e) => toggleWishlist(feat.id, e)}
                                  className="p-1.5 rounded-full bg-black/40 hover:bg-black/65 backdrop-blur-md transition"
                                  aria-label="Simpan wishlist"
                                >
                                  <Heart
                                    className={`w-3.5 h-3.5 ${
                                      isSaved ? 'fill-rose-500 text-rose-500' : 'text-white'
                                    }`}
                                  />
                                </button>
                              </div>

                              <div>
                                <p className="text-[10px] uppercase tracking-wider font-semibold text-white/80">
                                  {feat.genre}
                                </p>
                                <h3 className="text-sm font-extrabold text-white leading-snug line-clamp-2 mt-0.5">
                                  {feat.title}
                                </h3>
                              </div>

                              <div className="flex items-center justify-between pt-1 border-t border-white/15">
                                <div>
                                  <span className="text-[10px] text-white/75 block">Mulai dari</span>
                                  <span className="text-xs font-extrabold text-amber-300">
                                    {formatIDR(minPrice)}
                                  </span>
                                </div>
                                <span className="px-2.5 py-1 rounded-xl bg-white text-slate-950 text-[11px] font-bold">
                                  Pesan Tiket
                                </span>
                              </div>
                            </div>
                          </div>
                        );
                      })}
                  </div>
                </div>
              )}

              {/* Promo Banner */}
              <div className="p-3 rounded-2xl bg-gradient-to-r from-indigo-950/90 via-purple-950/80 to-fuchsia-950/80 border border-fuchsia-500/25 flex items-center justify-between gap-2">
                <div className="flex items-center gap-2.5">
                  <div className="w-8 h-8 rounded-xl bg-fuchsia-500/20 border border-fuchsia-400/30 flex items-center justify-center shrink-0">
                    <Tag className="w-4 h-4 text-fuchsia-300" />
                  </div>
                  <div>
                    <p className="text-[11px] font-bold text-white">
                      Promo Akhir Tahun & 2027: <span className="text-fuchsia-300">STAGE10</span> /{' '}
                      <span className="text-cyan-300">INDO2027</span>
                    </p>
                    <p className="text-[10px] text-slate-300">
                      Ditambah {TIER_BENEFITS[currentMember.tier]?.discountText} otomatis untuk akun {currentMember.tier}
                    </p>
                  </div>
                </div>
              </div>

              {/* Daftar Semua Konser */}
              <div className="space-y-2.5">
                <div className="flex items-center justify-between">
                  <h2 className="text-xs font-bold uppercase tracking-wider text-slate-300">
                    Jadwal Konser Indonesia ({filteredConcerts.length})
                  </h2>
                  {(selectedCity !== 'Semua Kota' || selectedGenre !== 'Semua Genre' || searchQuery) && (
                    <button
                      onClick={() => {
                        setSelectedCity('Semua Kota');
                        setSelectedGenre('Semua Genre');
                        setSearchQuery('');
                      }}
                      className="text-[11px] text-cyan-400 hover:underline font-medium"
                    >
                      Tampilkan Semua
                    </button>
                  )}
                </div>

                {filteredConcerts.length === 0 ? (
                  <div className="p-6 rounded-3xl bg-[#14182e] border border-white/10 text-center space-y-2">
                    <Music className="w-8 h-8 text-slate-500 mx-auto" />
                    <p className="text-xs font-semibold text-slate-300">Konser tidak ditemukan</p>
                    <p className="text-[11px] text-slate-400">
                      Coba ubah filter kota, genre, atau kata kunci pencarian.
                    </p>
                  </div>
                ) : (
                  <div className="space-y-3">
                    {filteredConcerts.map((concert) => {
                      const minPrice = Math.min(...concert.tiers.map((t) => t.price));
                      const totalStock = concert.tiers.reduce((acc, t) => acc + t.stock, 0);
                      const isSaved = currentMember.wishlist.includes(concert.id);

                      return (
                        <div
                          key={concert.id}
                          onClick={() => openConcertDetail(concert)}
                          className="rounded-3xl bg-[#14182e]/95 hover:bg-[#191e3a] border border-white/10 hover:border-fuchsia-500/40 p-3.5 transition cursor-pointer shadow-sm"
                        >
                          <div className="flex items-start justify-between gap-2">
                            <div className="flex items-center gap-1.5 flex-wrap">
                              <span className={`text-[10px] font-bold px-2 py-0.5 rounded-full border ${concert.tagColor}`}>
                                {concert.genre}
                              </span>
                              <span
                                className={`text-[10px] font-bold px-2 py-0.5 rounded-full border ${
                                  concert.status === 'Sold Out'
                                    ? 'bg-rose-500/20 text-rose-300 border-rose-500/40'
                                    : concert.status === 'Almost Sold Out'
                                    ? 'bg-amber-500/20 text-amber-300 border-amber-500/40'
                                    : 'bg-emerald-500/20 text-emerald-300 border-emerald-500/40'
                                }`}
                              >
                                {concert.status}
                              </span>
                            </div>

                            <button
                              onClick={(e) => toggleWishlist(concert.id, e)}
                              className="p-1.5 rounded-xl bg-white/5 hover:bg-white/10 transition"
                              aria-label="Simpan ke wishlist"
                            >
                              <Heart
                                className={`w-4 h-4 ${
                                  isSaved ? 'fill-rose-500 text-rose-500' : 'text-slate-400'
                                }`}
                              />
                            </button>
                          </div>

                          <h3 className="text-sm font-extrabold text-white mt-2 leading-snug">
                            {concert.title}
                          </h3>
                          <p className="text-[11px] text-fuchsia-300 font-medium mt-0.5">{concert.artist}</p>

                          <div className="mt-2.5 space-y-1 text-[11px] text-slate-400">
                            <div className="flex items-center gap-1.5">
                              <Calendar className="w-3.5 h-3.5 text-cyan-400 shrink-0" />
                              <span>
                                {formatDateID(concert.date)}
                                {concert.endDate && concert.endDate !== concert.date
                                  ? ` – ${formatDateID(concert.endDate)}`
                                  : ''}{' '}
                                • {concert.time}
                              </span>
                            </div>
                            <div className="flex items-center gap-1.5">
                              <MapPin className="w-3.5 h-3.5 text-fuchsia-400 shrink-0" />
                              <span className="truncate">{concert.venue}</span>
                            </div>
                          </div>

                          <div className="mt-3 pt-2.5 border-t border-white/10 flex items-center justify-between">
                            <div>
                              <span className="text-[10px] text-slate-400 block">
                                Mulai dari • Stok {totalStock}
                              </span>
                              <span className="text-xs font-extrabold text-emerald-300">
                                {formatIDR(minPrice)}
                              </span>
                            </div>
                            <button
                              onClick={(e) => {
                                e.stopPropagation();
                                openConcertDetail(concert);
                              }}
                              className="px-3 py-1.5 rounded-xl bg-gradient-to-r from-fuchsia-600 to-indigo-600 hover:from-fuchsia-500 hover:to-indigo-500 text-white text-[11px] font-bold shadow-md shadow-fuchsia-600/20 flex items-center gap-1"
                            >
                              <span>Detail & Tiket</span>
                              <ChevronRight className="w-3.5 h-3.5" />
                            </button>
                          </div>
                        </div>
                      );
                    })}
                  </div>
                )}
              </div>
            </div>
          )}

          {/* ==================== TAB 2: E-TICKET WALLET ==================== */}
          {activeTab === 'tickets' && (
            <div className="px-4 pt-3 space-y-4">
              <div className="flex items-center justify-between">
                <div>
                  <h1 className="text-base font-extrabold text-white flex items-center gap-2">
                    <Ticket className="w-4 h-4 text-cyan-400" /> E-Ticket Wallet
                  </h1>
                  <p className="text-[11px] text-slate-400">
                    Tiket aktif milik <span className="text-slate-200 font-semibold">{currentMember.name}</span>
                  </p>
                </div>
                <span className="px-2.5 py-1 rounded-xl bg-cyan-500/15 border border-cyan-400/30 text-cyan-300 text-xs font-bold">
                  {myTickets.length} Tiket
                </span>
              </div>

              {myTickets.length === 0 ? (
                <div className="p-7 rounded-3xl bg-[#14182e] border border-white/10 text-center space-y-3">
                  <Ticket className="w-10 h-10 text-slate-500 mx-auto" />
                  <p className="text-xs font-bold text-slate-200">Belum ada E-Ticket untuk akun ini</p>
                  <p className="text-[11px] text-slate-400">
                    Jelajahi jadwal konser Indonesia dan pesan tiket favoritmu secara instan.
                  </p>
                  <button
                    onClick={() => setActiveTab('home')}
                    className="px-4 py-2 rounded-xl bg-gradient-to-r from-fuchsia-600 to-purple-600 text-xs font-bold text-white"
                  >
                    Cari Konser Sekarang
                  </button>
                </div>
              ) : (
                <div className="space-y-3">
                  {myTickets.map((tix) => (
                    <div
                      key={tix.id}
                      className="rounded-3xl bg-gradient-to-br from-[#181d38] to-[#111427] border border-white/10 overflow-hidden shadow-lg"
                    >
                      <div className="p-3.5 bg-gradient-to-r from-fuchsia-600/25 via-purple-600/20 to-cyan-500/20 border-b border-dashed border-white/15 flex items-center justify-between">
                        <div>
                          <span className="text-[10px] font-mono text-cyan-300 font-semibold">
                            {tix.id}
                          </span>
                          <h3 className="text-xs font-extrabold text-white line-clamp-1 mt-0.5">
                            {tix.concertTitle}
                          </h3>
                        </div>
                        <span
                          className={`text-[10px] font-bold px-2 py-0.5 rounded-full border ${
                            tix.status === 'Confirmed'
                              ? 'bg-emerald-500/20 text-emerald-300 border-emerald-400/40'
                              : 'bg-rose-500/20 text-rose-300 border-rose-400/40'
                          }`}
                        >
                          {tix.status}
                        </span>
                      </div>

                      <div className="p-3.5 space-y-2 text-[11px]">
                        <div className="flex items-center justify-between text-slate-300">
                          <span className="flex items-center gap-1.5 text-slate-400">
                            <Calendar className="w-3.5 h-3.5 text-fuchsia-400" /> Jadwal
                          </span>
                          <span className="font-semibold">
                            {formatDateID(tix.date)} • {tix.time}
                          </span>
                        </div>
                        <div className="flex items-center justify-between text-slate-300">
                          <span className="flex items-center gap-1.5 text-slate-400">
                            <MapPin className="w-3.5 h-3.5 text-cyan-400" /> Venue
                          </span>
                          <span className="font-semibold text-right max-w-[210px] truncate">{tix.venue}</span>
                        </div>
                        <div className="flex items-center justify-between text-slate-300">
                          <span className="text-slate-400">Kategori & Jumlah</span>
                          <span className="font-bold text-amber-300">
                            {tix.tierName} × {tix.qty}
                          </span>
                        </div>
                        <div className="flex items-center justify-between pt-2 border-t border-white/10">
                          <div>
                            <span className="text-[10px] text-slate-400 block">Total Bayar</span>
                            <span className="text-xs font-extrabold text-emerald-300">
                              {formatIDR(tix.totalPaid)}
                            </span>
                          </div>
                          <button
                            onClick={() => setActiveQrTicket(tix)}
                            className="px-3 py-1.5 rounded-xl bg-white text-slate-950 font-bold text-[11px] flex items-center gap-1.5 hover:bg-slate-200 transition"
                          >
                            <QrCode className="w-3.5 h-3.5" />
                            <span>Tampilkan QR</span>
                          </button>
                        </div>
                      </div>
                    </div>
                  ))}
                </div>
              )}
            </div>
          )}

          {/* ==================== TAB 3: MEMBER PROFILE & LOYALTY ==================== */}
          {activeTab === 'member' && (
            <div className="px-4 pt-3 space-y-4">
              {/* Header Member + Ganti Akun */}
              <div className="flex items-center justify-between">
                <div>
                  <h1 className="text-base font-extrabold text-white flex items-center gap-2">
                    <User className="w-4 h-4 text-fuchsia-400" /> Member & Loyalty
                  </h1>
                  <p className="text-[11px] text-slate-400">Keanggotaan STAGE.ID & poin reward</p>
                </div>
                <button
                  onClick={() => setShowMemberSwitcher((prev) => !prev)}
                  className="px-2.5 py-1.5 rounded-xl bg-white/10 hover:bg-white/15 border border-white/10 text-[11px] font-semibold text-slate-200 flex items-center gap-1"
                >
                  <LogOut className="w-3 h-3 text-cyan-300" />
                  <span>Ganti Member</span>
                </button>
              </div>

              {/* Switcher Akun Member */}
              {showMemberSwitcher && (
                <div className="p-3 rounded-2xl bg-[#161b33] border border-cyan-500/30 space-y-2">
                  <p className="text-[11px] font-bold text-cyan-300">Pilih Profil Member Aktif:</p>
                  {members.map((m) => (
                    <button
                      key={m.id}
                      onClick={() => {
                        setActiveMemberId(m.id);
                        setShowMemberSwitcher(false);
                        triggerToast(`Masuk sebagai ${m.name} (${m.tier})`);
                      }}
                      className={`w-full p-2.5 rounded-xl border text-left flex items-center justify-between transition ${
                        m.id === currentMember.id
                          ? 'bg-fuchsia-500/20 border-fuchsia-400/50 text-white'
                          : 'bg-white/5 border-white/5 text-slate-300 hover:bg-white/10'
                      }`}
                    >
                      <div>
                        <p className="text-xs font-bold">{m.name}</p>
                        <p className="text-[10px] text-slate-400">
                          {m.id} • {m.city} • {m.points.toLocaleString('id-ID')} pts
                        </p>
                      </div>
                      <span className="text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-300">
                        {m.tier}
                      </span>
                    </button>
                  ))}
                </div>
              )}

              {/* Member Card */}
              <div className="p-4 rounded-3xl bg-gradient-to-br from-fuchsia-600/30 via-purple-700/25 to-cyan-600/25 border border-white/15 shadow-xl space-y-3">
                <div className="flex items-start justify-between">
                  <div>
                    <span className="text-[10px] font-mono text-slate-300">{currentMember.id}</span>
                    <h2 className="text-base font-extrabold text-white">{currentMember.name}</h2>
                    <p className="text-[11px] text-slate-300">
                      {currentMember.email} • {currentMember.city}
                    </p>
                  </div>
                  <span
                    className={`text-[10px] font-bold px-2.5 py-1 rounded-full border ${
                      TIER_BENEFITS[currentMember.tier]?.badge
                    }`}
                  >
                    {currentMember.tier}
                  </span>
                </div>

                <div className="grid grid-cols-3 gap-2 pt-2 border-t border-white/15 text-center">
                  <div className="p-2 rounded-2xl bg-black/25">
                    <span className="text-[10px] text-slate-400 block">Poin Loyalitas</span>
                    <span className="text-xs font-extrabold text-amber-300">
                      {currentMember.points.toLocaleString('id-ID')}
                    </span>
                  </div>
                  <div className="p-2 rounded-2xl bg-black/25">
                    <span className="text-[10px] text-slate-400 block">Benefit Diskon</span>
                    <span className="text-xs font-extrabold text-emerald-300">
                      {Math.round((TIER_BENEFITS[currentMember.tier]?.discount || 0) * 100)}%
                    </span>
                  </div>
                  <div className="p-2 rounded-2xl bg-black/25">
                    <span className="text-[10px] text-slate-400 block">Tiket Dimiliki</span>
                    <span className="text-xs font-extrabold text-cyan-300">{myTickets.length}</span>
                  </div>
                </div>

                <div className="text-[10px] text-slate-300 flex items-center justify-between">
                  <span>Target Berikutnya: {TIER_BENEFITS[currentMember.tier]?.nextTier}</span>
                  <span className="text-amber-300 font-semibold">1 pt / Rp10.000</span>
                </div>
              </div>

              {/* Sub-nav Member: Overview | Wishlist | Riwayat */}
              <div className="grid grid-cols-3 gap-1.5 p-1 rounded-2xl bg-[#14182e] border border-white/10 text-[11px] font-bold">
                <button
                  onClick={() => setMemberSubTab('overview')}
                  className={`py-2 rounded-xl transition ${
                    memberSubTab === 'overview'
                      ? 'bg-fuchsia-600 text-white'
                      : 'text-slate-400 hover:text-slate-200'
                  }`}
                >
                  Benefit Tier
                </button>
                <button
                  onClick={() => setMemberSubTab('wishlist')}
                  className={`py-2 rounded-xl transition ${
                    memberSubTab === 'wishlist'
                      ? 'bg-fuchsia-600 text-white'
                      : 'text-slate-400 hover:text-slate-200'
                  }`}
                >
                  Wishlist ({myWishlistConcerts.length})
                </button>
                <button
                  onClick={() => setMemberSubTab('history')}
                  className={`py-2 rounded-xl transition ${
                    memberSubTab === 'history'
                      ? 'bg-fuchsia-600 text-white'
                      : 'text-slate-400 hover:text-slate-200'
                  }`}
                >
                  Riwayat ({myTickets.length})
                </button>
              </div>

              {memberSubTab === 'overview' && (
                <div className="space-y-2.5">
                  {Object.entries(TIER_BENEFITS).map(([tierKey, info]) => {
                    const isCurrent = currentMember.tier === tierKey;
                    return (
                      <div
                        key={tierKey}
                        className={`p-3 rounded-2xl border flex items-center justify-between ${
                          isCurrent
                            ? 'bg-[#1a1f3d] border-amber-400/50'
                            : 'bg-[#14182e] border-white/10 opacity-85'
                        }`}
                      >
                        <div>
                          <div className="flex items-center gap-2">
                            <span className="text-xs font-extrabold text-white">{info.label}</span>
                            {isCurrent && (
                              <span className="text-[9px] px-1.5 py-0.5 rounded bg-amber-400/20 text-amber-300 font-bold">
                                AKTIF
                              </span>
                            )}
                          </div>
                          <p className="text-[11px] text-slate-400 mt-0.5">{info.discountText}</p>
                        </div>
                        <Award className="w-5 h-5 text-amber-400 shrink-0" />
                      </div>
                    );
                  })}
                </div>
              )}

              {memberSubTab === 'wishlist' && (
                <div className="space-y-2.5">
                  {myWishlistConcerts.length === 0 ? (
                    <div className="p-5 rounded-2xl bg-[#14182e] border border-white/10 text-center text-xs text-slate-400">
                      Belum ada konser di wishlist. Tekan ikon hati pada konser favoritmu.
                    </div>
                  ) : (
                    myWishlistConcerts.map((wc) => (
                      <div
                        key={wc.id}
                        onClick={() => openConcertDetail(wc)}
                        className="p-3 rounded-2xl bg-[#14182e] border border-white/10 hover:border-fuchsia-400/40 flex items-center justify-between gap-2 cursor-pointer"
                      >
                        <div>
                          <p className="text-xs font-bold text-white line-clamp-1">{wc.title}</p>
                          <p className="text-[10px] text-slate-400">
                            {wc.city} • {formatDateID(wc.date)}
                          </p>
                        </div>
                        <ChevronRight className="w-4 h-4 text-slate-400 shrink-0" />
                      </div>
                    ))
                  )}
                </div>
              )}

              {memberSubTab === 'history' && (
                <div className="space-y-2.5">
                  {myTickets.length === 0 ? (
                    <div className="p-5 rounded-2xl bg-[#14182e] border border-white/10 text-center text-xs text-slate-400">
                      Belum ada riwayat transaksi tiket.
                    </div>
                  ) : (
                    myTickets.map((b) => (
                      <div
                        key={b.id}
                        className="p-3 rounded-2xl bg-[#14182e] border border-white/10 space-y-1 text-[11px]"
                      >
                        <div className="flex items-center justify-between">
                          <span className="font-mono text-cyan-300 font-semibold">{b.id}</span>
                          <span className="text-emerald-300 font-bold">{formatIDR(b.totalPaid)}</span>
                        </div>
                        <p className="font-bold text-white">{b.concertTitle}</p>
                        <p className="text-[10px] text-slate-400">
                          {b.tierName} × {b.qty} • {b.paymentMethod} • {b.createdAt}
                        </p>
                      </div>
                    ))
                  )}
                </div>
              )}
            </div>
          )}

          {/* ==================== TAB 4: ADMIN PANEL ==================== */}
          {activeTab === 'admin' && (
            <div className="px-4 pt-3 space-y-4">
              <div className="flex items-center justify-between">
                <div>
                  <h1 className="text-base font-extrabold text-white flex items-center gap-2">
                    <ShieldCheck className="w-4 h-4 text-emerald-400" /> Admin Console
                  </h1>
                  <p className="text-[11px] text-slate-400">Kelola konser, harga, stok, member & transaksi</p>
                </div>
                <span className="px-2 py-1 rounded-xl bg-emerald-500/15 border border-emerald-400/30 text-emerald-300 text-[10px] font-bold">
                  ADMIN MODE
                </span>
              </div>

              {/* Admin Sub-Navigation */}
              <div className="grid grid-cols-4 gap-1 p-1 rounded-2xl bg-[#14182e] border border-white/10 text-[10px] font-bold">
                {[
                  { id: 'overview', label: 'Ringkasan' },
                  { id: 'events', label: 'Konser' },
                  { id: 'members', label: 'Member' },
                  { id: 'orders', label: 'Order' },
                ].map((tab) => (
                  <button
                    key={tab.id}
                    onClick={() => setAdminSection(tab.id)}
                    className={`py-2 rounded-xl transition ${
                      adminSection === tab.id
                        ? 'bg-gradient-to-r from-emerald-600 to-teal-600 text-white'
                        : 'text-slate-400 hover:text-slate-200'
                    }`}
                  >
                    {tab.label}
                  </button>
                ))}
              </div>

              {/* ADMIN SECTION 1: RINGKASAN & METRIK */}
              {adminSection === 'overview' && (
                <div className="space-y-3">
                  <div className="grid grid-cols-2 gap-2.5">
                    <div className="p-3 rounded-2xl bg-[#14182e] border border-white/10">
                      <div className="flex items-center justify-between text-slate-400 text-[10px]">
                        <span>Total Pendapatan</span>
                        <TrendingUp className="w-3.5 h-3.5 text-emerald-400" />
                      </div>
                      <p className="text-xs font-extrabold text-emerald-300 mt-1">
                        {formatIDR(adminStats.totalRevenue)}
                      </p>
                    </div>
                    <div className="p-3 rounded-2xl bg-[#14182e] border border-white/10">
                      <div className="flex items-center justify-between text-slate-400 text-[10px]">
                        <span>Tiket Terjual</span>
                        <Ticket className="w-3.5 h-3.5 text-cyan-400" />
                      </div>
                      <p className="text-sm font-extrabold text-cyan-300 mt-1">
                        {adminStats.totalTicketsSold} Tiket
                      </p>
                    </div>
                    <div className="p-3 rounded-2xl bg-[#14182e] border border-white/10">
                      <div className="flex items-center justify-between text-slate-400 text-[10px]">
                        <span>Konser Aktif</span>
                        <BarChart3 className="w-3.5 h-3.5 text-fuchsia-400" />
                      </div>
                      <p className="text-sm font-extrabold text-fuchsia-300 mt-1">
                        {adminStats.activeEventsCount} / {concerts.length}
                      </p>
                    </div>
                    <div className="p-3 rounded-2xl bg-[#14182e] border border-white/10">
                      <div className="flex items-center justify-between text-slate-400 text-[10px]">
                        <span>Member Terdaftar</span>
                        <Users className="w-3.5 h-3.5 text-amber-400" />
                      </div>
                      <p className="text-sm font-extrabold text-amber-300 mt-1">
                        {adminStats.totalMembers} Akun
                      </p>
                    </div>
                  </div>

                  <div className="p-3.5 rounded-2xl bg-[#14182e] border border-white/10 space-y-2">
                    <h3 className="text-xs font-bold text-white">Aksi Cepat Admin</h3>
                    <div className="grid grid-cols-2 gap-2">
                      <button
                        onClick={() => {
                          setAdminSection('events');
                          setShowAddConcertForm(true);
                        }}
                        className="p-2.5 rounded-xl bg-fuchsia-600/20 hover:bg-fuchsia-600/30 border border-fuchsia-400/30 text-fuchsia-200 text-[11px] font-bold flex items-center justify-center gap-1.5"
                      >
                        <Plus className="w-3.5 h-3.5" /> Tambah Konser
                      </button>
                      <button
                        onClick={() => setAdminSection('orders')}
                        className="p-2.5 rounded-xl bg-cyan-600/20 hover:bg-cyan-600/30 border border-cyan-400/30 text-cyan-200 text-[11px] font-bold flex items-center justify-center gap-1.5"
                      >
                        <Ticket className="w-3.5 h-3.5" /> Cek Transaksi
                      </button>
                    </div>
                  </div>
                </div>
              )}

              {/* ADMIN SECTION 2: KELOLA KONSER */}
              {adminSection === 'events' && (
                <div className="space-y-3">
                  <div className="flex items-center justify-between">
                    <span className="text-xs font-bold text-slate-300">Katalog ({concerts.length})</span>
                    <button
                      onClick={() => setShowAddConcertForm((prev) => !prev)}
                      className="px-3 py-1.5 rounded-xl bg-gradient-to-r from-fuchsia-600 to-purple-600 text-white text-[11px] font-bold flex items-center gap-1"
                    >
                      <Plus className="w-3.5 h-3.5" />
                      <span>{showAddConcertForm ? 'Tutup Form' : 'Konser Baru'}</span>
                    </button>
                  </div>

                  {showAddConcertForm && (
                    <form
                      onSubmit={handleAddConcert}
                      className="p-3.5 rounded-2xl bg-[#161b33] border border-fuchsia-500/35 space-y-2.5 text-xs"
                    >
                      <p className="font-bold text-fuchsia-300">Tambah Jadwal Konser Baru</p>
                      <input
                        type="text"
                        required
                        placeholder="Nama Konser (cth: Sheila On 7 Live)"
                        value={newConcertForm.title}
                        onChange={(e) => setNewConcertForm({ ...newConcertForm, title: e.target.value })}
                        className="w-full px-3 py-2 rounded-xl bg-black/30 border border-white/10 text-white text-xs"
                      />
                      <input
                        type="text"
                        required
                        placeholder="Artis / Lineup"
                        value={newConcertForm.artist}
                        onChange={(e) => setNewConcertForm({ ...newConcertForm, artist: e.target.value })}
                        className="w-full px-3 py-2 rounded-xl bg-black/30 border border-white/10 text-white text-xs"
                      />
                      <div className="grid grid-cols-2 gap-2">
                        <select
                          value={newConcertForm.city}
                          onChange={(e) => setNewConcertForm({ ...newConcertForm, city: e.target.value })}
                          className="px-2.5 py-2 rounded-xl bg-[#0c0e1d] border border-white/10 text-white text-xs"
                        >
                          {CITIES.filter((c) => c !== 'Semua Kota').map((c) => (
                            <option key={c} value={c}>
                              {c}
                            </option>
                          ))}
                        </select>
                        <select
                          value={newConcertForm.genre}
                          onChange={(e) => setNewConcertForm({ ...newConcertForm, genre: e.target.value })}
                          className="px-2.5 py-2 rounded-xl bg-[#0c0e1d] border border-white/10 text-white text-xs"
                        >
                          {GENRES.filter((g) => g !== 'Semua Genre').map((g) => (
                            <option key={g} value={g}>
                              {g}
                            </option>
                          ))}
                        </select>
                      </div>
                      <input
                        type="text"
                        placeholder="Venue / Gedung"
                        value={newConcertForm.venue}
                        onChange={(e) => setNewConcertForm({ ...newConcertForm, venue: e.target.value })}
                        className="w-full px-3 py-2 rounded-xl bg-black/30 border border-white/10 text-white text-xs"
                      />
                      <div className="grid grid-cols-2 gap-2">
                        <input
                          type="date"
                          value={newConcertForm.date}
                          onChange={(e) => setNewConcertForm({ ...newConcertForm, date: e.target.value })}
                          className="px-2.5 py-2 rounded-xl bg-black/30 border border-white/10 text-white text-xs"
                        />
                        <input
                          type="text"
                          placeholder="Jam (cth: 19:30 WIB)"
                          value={newConcertForm.time}
                          onChange={(e) => setNewConcertForm({ ...newConcertForm, time: e.target.value })}
                          className="px-2.5 py-2 rounded-xl bg-black/30 border border-white/10 text-white text-xs"
                        />
                      </div>
                      <div className="grid grid-cols-2 gap-2">
                        <div>
                          <label className="text-[10px] text-slate-400">Harga Tier 1 (Rp)</label>
                          <input
                            type="number"
                            value={newConcertForm.tierPrice}
                            onChange={(e) =>
                              setNewConcertForm({ ...newConcertForm, tierPrice: e.target.value })
                            }
                            className="w-full px-2.5 py-1.5 rounded-xl bg-black/30 border border-white/10 text-white text-xs mt-0.5"
                          />
                        </div>
                        <div>
                          <label className="text-[10px] text-slate-400">Stok Tiket</label>
                          <input
                            type="number"
                            value={newConcertForm.tierStock}
                            onChange={(e) =>
                              setNewConcertForm({ ...newConcertForm, tierStock: e.target.value })
                            }
                            className="w-full px-2.5 py-1.5 rounded-xl bg-black/30 border border-white/10 text-white text-xs mt-0.5"
                          />
                        </div>
                      </div>
                      <button
                        type="submit"
                        className="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs"
                      >
                        Simpan Konser ke Katalog
                      </button>
                    </form>
                  )}

                  <div className="space-y-2.5">
                    {concerts.map((c) => {
                      const firstTier = c.tiers[0] || { price: 0, stock: 0 };
                      const isEditing = editingConcertId === c.id;
                      return (
                        <div
                          key={c.id}
                          className="p-3 rounded-2xl bg-[#14182e] border border-white/10 space-y-2 text-[11px]"
                        >
                          <div className="flex items-start justify-between gap-2">
                            <div>
                              <p className="font-bold text-white line-clamp-1">{c.title}</p>
                              <p className="text-[10px] text-slate-400">
                                {c.city} • {formatDateID(c.date)} • {firstTier.name}:{' '}
                                <span className="text-emerald-300 font-semibold">
                                  {formatIDR(firstTier.price)}
                                </span>{' '}
                                (Stok: {firstTier.stock})
                              </p>
                            </div>
                            <button
                              onClick={() => handleCycleConcertStatus(c.id)}
                              className="px-2 py-0.5 rounded-full bg-white/10 hover:bg-white/20 text-[10px] font-bold text-amber-300 shrink-0"
                            >
                              {c.status}
                            </button>
                          </div>

                          {isEditing ? (
                            <div className="grid grid-cols-3 gap-1.5 pt-1">
                              <input
                                id={`price-${c.id}`}
                                type="number"
                                defaultValue={firstTier.price}
                                className="px-2 py-1 rounded-lg bg-black/40 border border-white/15 text-white text-[11px]"
                              />
                              <input
                                id={`stock-${c.id}`}
                                type="number"
                                defaultValue={firstTier.stock}
                                className="px-2 py-1 rounded-lg bg-black/40 border border-white/15 text-white text-[11px]"
                              />
                              <button
                                onClick={() => {
                                  const pVal = document.getElementById(`price-${c.id}`)?.value;
                                  const sVal = document.getElementById(`stock-${c.id}`)?.value;
                                  handleQuickUpdateTier(c.id, pVal, sVal);
                                }}
                                className="px-2 py-1 rounded-lg bg-emerald-600 text-white font-bold text-[11px]"
                              >
                                Simpan
                              </button>
                            </div>
                          ) : (
                            <div className="flex items-center justify-end gap-1.5 pt-1 border-t border-white/5">
                              <button
                                onClick={() => setEditingConcertId(c.id)}
                                className="px-2 py-1 rounded-lg bg-white/5 hover:bg-white/10 text-cyan-300 flex items-center gap-1 text-[10px]"
                              >
                                <Edit3 className="w-3 h-3" /> Edit Harga/Stok
                              </button>
                              <button
                                onClick={() => handleDeleteConcert(c.id)}
                                className="px-2 py-1 rounded-lg bg-rose-500/10 hover:bg-rose-500/20 text-rose-300 flex items-center gap-1 text-[10px]"
                              >
                                <Trash2 className="w-3 h-3" /> Hapus
                              </button>
                            </div>
                          )}
                        </div>
                      );
                    })}
                  </div>
                </div>
              )}

              {/* ADMIN SECTION 3: KELOLA MEMBER */}
              {adminSection === 'members' && (
                <div className="space-y-2.5">
                  <p className="text-xs font-bold text-slate-300">Daftar Member & Loyalitas</p>
                  {members.map((m) => (
                    <div
                      key={m.id}
                      className="p-3 rounded-2xl bg-[#14182e] border border-white/10 space-y-2 text-[11px]"
                    >
                      <div className="flex items-center justify-between">
                        <div>
                          <p className="font-bold text-white">{m.name}</p>
                          <p className="text-[10px] text-slate-400">
                            {m.id} • {m.city} • {m.points.toLocaleString('id-ID')} pts
                          </p>
                        </div>
                        <button
                          onClick={() => {
                            setActiveMemberId(m.id);
                            triggerToast(`Akun aktif dialihkan ke ${m.name}`);
                          }}
                          className="px-2 py-1 rounded-lg bg-cyan-500/15 text-cyan-300 text-[10px] font-bold"
                        >
                          {activeMemberId === m.id ? 'Sedang Aktif' : 'Pakai Akun'}
                        </button>
                      </div>
                      <div className="flex items-center justify-between pt-1.5 border-t border-white/10">
                        <span className="text-[10px] text-slate-400">Ubah Tier:</span>
                        <div className="flex gap-1">
                          {['Silver', 'Gold', 'VIP Pass'].map((t) => (
                            <button
                              key={t}
                              onClick={() => handleChangeMemberTier(m.id, t)}
                              className={`px-2 py-0.5 rounded-lg text-[10px] font-bold border ${
                                m.tier === t
                                  ? 'bg-amber-500/25 text-amber-300 border-amber-400/50'
                                  : 'bg-white/5 text-slate-400 border-white/10'
                              }`}
                            >
                              {t}
                            </button>
                          ))}
                        </div>
                      </div>
                    </div>
                  ))}
                </div>
              )}

              {/* ADMIN SECTION 4: KELOLA ORDER / BOOKING */}
              {adminSection === 'orders' && (
                <div className="space-y-2.5">
                  <p className="text-xs font-bold text-slate-300">Semua Transaksi Tiket ({bookings.length})</p>
                  {bookings.map((ord) => (
                    <div
                      key={ord.id}
                      className="p-3 rounded-2xl bg-[#14182e] border border-white/10 space-y-1.5 text-[11px]"
                    >
                      <div className="flex items-center justify-between">
                        <span className="font-mono text-cyan-300 font-semibold">{ord.id}</span>
                        <span className="font-bold text-emerald-300">{formatIDR(ord.totalPaid)}</span>
                      </div>
                      <p className="font-bold text-white line-clamp-1">{ord.concertTitle}</p>
                      <div className="flex items-center justify-between text-[10px] text-slate-400 pt-1 border-t border-white/10">
                        <span>
                          {ord.memberName} • {ord.tierName} (×{ord.qty})
                        </span>
                        <button
                          onClick={() => handleToggleBookingStatus(ord.id)}
                          className={`px-2 py-0.5 rounded-full font-bold ${
                            ord.status === 'Confirmed'
                              ? 'bg-emerald-500/20 text-emerald-300'
                              : 'bg-rose-500/20 text-rose-300'
                          }`}
                        >
                          {ord.status}
                        </button>
                      </div>
                    </div>
                  ))}
                </div>
              )}
            </div>
          )}
        </div>

        {/* ==================== BOTTOM NAVIGATION BAR ==================== */}
        <div className="shrink-0 bg-[#0e1124]/95 backdrop-blur-xl border-t border-white/10 px-2 py-2 flex items-center justify-around">
          {[
            { id: 'home', label: 'Konser', icon: Music },
            { id: 'tickets', label: 'E-Ticket', icon: Ticket, badge: myTickets.length },
            { id: 'member', label: 'Member', icon: User },
            { id: 'admin', label: 'Admin', icon: ShieldCheck },
          ].map((item) => {
            const Icon = item.icon;
            const active = activeTab === item.id;
            return (
              <button
                key={item.id}
                onClick={() => setActiveTab(item.id)}
                className={`relative flex flex-col items-center justify-center py-1 px-3 rounded-2xl transition ${
                  active ? 'text-fuchsia-300 bg-fuchsia-500/15' : 'text-slate-400 hover:text-slate-200'
                }`}
              >
                <Icon className="w-4 h-4" />
                <span className="text-[10px] font-bold mt-0.5">{item.label}</span>
                {item.badge > 0 && (
                  <span className="absolute -top-0.5 right-1.5 min-w-[15px] h-[15px] px-1 rounded-full bg-cyan-400 text-slate-950 text-[9px] font-extrabold flex items-center justify-center">
                    {item.badge}
                  </span>
                )}
              </button>
            );
          })}
        </div>

        {/* ==================== MODAL DETAIL KONSER & CHECKOUT ==================== */}
        {selectedConcert && (
          <div className="fixed inset-0 sm:absolute sm:rounded-[38px] z-40 bg-black/80 backdrop-blur-md flex flex-col justify-end">
            <div className="bg-[#101326] border-t border-white/15 rounded-t-3xl max-h-[90%] flex flex-col overflow-hidden">
              {/* Top Bar Modal */}
              <div className="px-4 py-3 border-b border-white/10 flex items-center justify-between">
                <button
                  onClick={() => {
                    setSelectedConcertId(null);
                    setCheckoutSuccessBooking(null);
                  }}
                  className="flex items-center gap-1 text-xs font-bold text-slate-300 hover:text-white"
                >
                  <ChevronLeft className="w-4 h-4" /> Kembali
                </button>
                <span className="text-[11px] font-bold text-fuchsia-300 uppercase tracking-wider">
                  {selectedConcert.city} • {selectedConcert.genre}
                </span>
                <button
                  onClick={(e) => toggleWishlist(selectedConcert.id, e)}
                  className="p-1.5 rounded-xl bg-white/5 hover:bg-white/10"
                  aria-label="Simpan favorit"
                >
                  <Heart
                    className={`w-4 h-4 ${
                      currentMember.wishlist.includes(selectedConcert.id)
                        ? 'fill-rose-500 text-rose-500'
                        : 'text-slate-300'
                    }`}
                  />
                </button>
              </div>

              {/* Body Modal Scrollable */}
              <div className="flex-1 overflow-y-auto p-4 space-y-4">
                {checkoutSuccessBooking ? (
                  <div className="p-4 rounded-3xl bg-gradient-to-br from-emerald-950/90 to-slate-900 border border-emerald-400/40 text-center space-y-3">
                    <div className="w-12 h-12 rounded-2xl bg-emerald-500/20 border border-emerald-400/40 flex items-center justify-center mx-auto">
                      <CheckCircle2 className="w-7 h-7 text-emerald-400" />
                    </div>
                    <div>
                      <p className="text-xs font-bold text-emerald-300 uppercase tracking-wider">
                        Pembayaran Berhasil
                      </p>
                      <h3 className="text-base font-extrabold text-white mt-0.5">
                        {checkoutSuccessBooking.id}
                      </h3>
                      <p className="text-[11px] text-slate-300 mt-1">
                        {checkoutSuccessBooking.concertTitle} ({checkoutSuccessBooking.tierName} ×{' '}
                        {checkoutSuccessBooking.qty})
                      </p>
                    </div>

                    <div className="p-3 rounded-2xl bg-black/35 text-[11px] space-y-1 text-left">
                      <div className="flex justify-between">
                        <span className="text-slate-400">Metode Bayar</span>
                        <span className="text-white font-semibold">
                          {checkoutSuccessBooking.paymentMethod}
                        </span>
                      </div>
                      <div className="flex justify-between">
                        <span className="text-slate-400">Total Dibayar</span>
                        <span className="text-emerald-300 font-extrabold">
                          {formatIDR(checkoutSuccessBooking.totalPaid)}
                        </span>
                      </div>
                    </div>

                    <div className="flex gap-2 pt-1">
                      <button
                        onClick={() => {
                          setSelectedConcertId(null);
                          setCheckoutSuccessBooking(null);
                          setActiveTab('tickets');
                        }}
                        className="flex-1 py-2.5 rounded-xl bg-gradient-to-r from-cyan-500 to-indigo-600 text-white font-bold text-xs"
                      >
                        Lihat E-Ticket
                      </button>
                      <button
                        onClick={() => {
                          setSelectedConcertId(null);
                          setCheckoutSuccessBooking(null);
                        }}
                        className="px-4 py-2.5 rounded-xl bg-white/10 text-slate-200 font-bold text-xs"
                      >
                        Selesai
                      </button>
                    </div>
                  </div>
                ) : (
                  <>
                    {/* Hero Banner Event */}
                    <div className={`p-4 rounded-3xl bg-gradient-to-br ${selectedConcert.accent} relative overflow-hidden`}>
                      <div className="absolute inset-0 bg-slate-950/45" />
                      <div className="relative z-10 space-y-1.5">
                        <span className="inline-block px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-black/45 text-white">
                          {selectedConcert.status}
                        </span>
                        <h2 className="text-base font-extrabold text-white leading-snug">
                          {selectedConcert.title}
                        </h2>
                        <p className="text-xs font-semibold text-amber-200">{selectedConcert.artist}</p>
                        <div className="pt-1 flex flex-wrap gap-3 text-[11px] text-white/90">
                          <span className="flex items-center gap-1">
                            <Calendar className="w-3.5 h-3.5" /> {formatDateID(selectedConcert.date)}
                          </span>
                          <span className="flex items-center gap-1">
                            <Clock className="w-3.5 h-3.5" /> {selectedConcert.time}
                          </span>
                        </div>
                        <p className="text-[11px] text-white/85 flex items-center gap-1">
                          <MapPin className="w-3.5 h-3.5 shrink-0" /> {selectedConcert.venue}
                        </p>
                      </div>
                    </div>

                    {/* Deskripsi */}
                    <p className="text-xs text-slate-300 leading-relaxed">{selectedConcert.description}</p>

                    {/* Pilih Kategori / Tier Tiket */}
                    <div className="space-y-2">
                      <h3 className="text-xs font-bold uppercase tracking-wider text-slate-300">
                        1. Pilih Kategori Tiket
                      </h3>
                      {selectedConcert.tiers.map((tier) => {
                        const isSelected = selectedTier?.id === tier.id;
                        const outOfStock = tier.stock <= 0;
                        return (
                          <button
                            key={tier.id}
                            disabled={outOfStock}
                            onClick={() => {
                              setSelectedTierId(tier.id);
                              setTicketQty(1);
                            }}
                            className={`w-full p-3 rounded-2xl border text-left transition ${
                              outOfStock
                                ? 'bg-white/5 border-white/5 opacity-50 cursor-not-allowed'
                                : isSelected
                                ? 'bg-fuchsia-500/15 border-fuchsia-400 text-white'
                                : 'bg-[#151930] border-white/10 text-slate-200 hover:border-white/25'
                            }`}
                          >
                            <div className="flex items-center justify-between">
                              <span className="text-xs font-extrabold">{tier.name}</span>
                              <span className="text-xs font-extrabold text-emerald-300">
                                {formatIDR(tier.price)}
                              </span>
                            </div>
                            <p className="text-[10px] text-slate-400 mt-0.5">{tier.benefit}</p>
                            <div className="flex items-center justify-between mt-1.5 text-[10px]">
                              <span className={outOfStock ? 'text-rose-400' : 'text-cyan-300'}>
                                {outOfStock ? 'Habis Terjual' : `Sisa ${tier.stock} tiket`}
                              </span>
                              {isSelected && (
                                <span className="text-fuchsia-300 font-bold flex items-center gap-0.5">
                                  <Check className="w-3 h-3" /> Dipilih
                                </span>
                              )}
                            </div>
                          </button>
                        );
                      })}
                    </div>

                    {/* Jumlah Tiket Stepper */}
                    {selectedTier && selectedTier.stock > 0 && (
                      <div className="p-3 rounded-2xl bg-[#151930] border border-white/10 flex items-center justify-between">
                        <div>
                          <p className="text-xs font-bold text-white">2. Jumlah Tiket</p>
                          <p className="text-[10px] text-slate-400">Maksimal {Math.min(6, selectedTier.stock)} tiket / transaksi</p>
                        </div>
                        <div className="flex items-center gap-2.5">
                          <button
                            onClick={() => setTicketQty((q) => Math.max(1, q - 1))}
                            className="w-8 h-8 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-white"
                            aria-label="Kurangi jumlah"
                          >
                            <Minus className="w-3.5 h-3.5" />
                          </button>
                          <span className="text-sm font-extrabold text-white w-5 text-center">
                            {ticketQty}
                          </span>
                          <button
                            onClick={() =>
                              setTicketQty((q) => Math.min(6, selectedTier.stock, q + 1))
                            }
                            className="w-8 h-8 rounded-xl bg-white/10 hover:bg-white/20 flex items-center justify-center text-white"
                            aria-label="Tambah jumlah"
                          >
                            <Plus className="w-3.5 h-3.5" />
                          </button>
                        </div>
                      </div>
                    )}

                    {/* Kode Promo */}
                    <div className="p-3 rounded-2xl bg-[#151930] border border-white/10 space-y-2">
                      <p className="text-xs font-bold text-white">3. Kode Promo (Opsional)</p>
                      <div className="flex gap-2">
                        <input
                          type="text"
                          value={promoCode}
                          onChange={(e) => setPromoCode(e.target.value)}
                          placeholder="STAGE10 atau INDO2027"
                          className="flex-1 px-3 py-2 rounded-xl bg-black/30 border border-white/10 text-xs text-white placeholder:text-slate-500 uppercase"
                        />
                        <button
                          type="button"
                          onClick={handleApplyPromo}
                          className="px-3 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/40 text-cyan-200 text-xs font-bold"
                        >
                          Pakai
                        </button>
                      </div>
                      {appliedPromo && (
                        <p className="text-[10px] text-emerald-300 font-semibold">
                          ✓ {appliedPromo.label} aktif
                        </p>
                      )}
                    </div>

                    {/* Metode Pembayaran */}
                    <div className="p-3 rounded-2xl bg-[#151930] border border-white/10 space-y-2">
                      <p className="text-xs font-bold text-white flex items-center gap-1.5">
                        <CreditCard className="w-3.5 h-3.5 text-fuchsia-400" /> 4. Metode Pembayaran
                      </p>
                      <div className="grid grid-cols-3 gap-1.5 text-[10px] font-bold">
                        {['QRIS Instan', 'Virtual Account BCA', 'E-Wallet GoPay'].map((method) => (
                          <button
                            key={method}
                            type="button"
                            onClick={() => setPaymentMethod(method)}
                            className={`py-2 px-1.5 rounded-xl border transition ${
                              paymentMethod === method
                                ? 'bg-fuchsia-600/25 border-fuchsia-400 text-white'
                                : 'bg-white/5 border-white/10 text-slate-400'
                            }`}
                          >
                            {method}
                          </button>
                        ))}
                      </div>
                    </div>

                    {/* Ringkasan Harga */}
                    {selectedTier && selectedTier.stock > 0 && (
                      <div className="p-3.5 rounded-2xl bg-[#0b0d1b] border border-white/10 space-y-1.5 text-[11px]">
                        <div className="flex justify-between text-slate-400">
                          <span>Subtotal ({ticketQty} tiket)</span>
                          <span className="text-slate-200">{formatIDR(priceSummary.subtotal)}</span>
                        </div>
                        {priceSummary.memberDiscount > 0 && (
                          <div className="flex justify-between text-amber-300">
                            <span>Diskon Member ({currentMember.tier})</span>
                            <span>-{formatIDR(priceSummary.memberDiscount)}</span>
                          </div>
                        )}
                        {priceSummary.promoDiscount > 0 && (
                          <div className="flex justify-between text-cyan-300">
                            <span>Promo ({appliedPromo.code})</span>
                            <span>-{formatIDR(priceSummary.promoDiscount)}</span>
                          </div>
                        )}
                        <div className="flex justify-between text-slate-400">
                          <span>Biaya Layanan (2,5%)</span>
                          <span className="text-slate-200">{formatIDR(priceSummary.adminFee)}</span>
                        </div>
                        <div className="flex justify-between pt-2 border-t border-white/10 text-xs font-extrabold">
                          <span className="text-white">Total Bayar</span>
                          <span className="text-emerald-300">{formatIDR(priceSummary.total)}</span>
                        </div>
                        <p className="text-[10px] text-amber-300/90 text-right">
                          +{priceSummary.earnedPoints} poin loyalitas setelah transaksi
                        </p>
                      </div>
                    )}
                  </>
                )}
              </div>

              {/* Sticky Checkout CTA */}
              {!checkoutSuccessBooking && selectedTier && selectedTier.stock > 0 && (
                <div className="p-3.5 bg-[#0c0e1d] border-t border-white/10 flex items-center justify-between gap-3">
                  <div>
                    <span className="text-[10px] text-slate-400 block">Total Pembayaran</span>
                    <span className="text-sm font-extrabold text-emerald-300">
                      {formatIDR(priceSummary.total)}
                    </span>
                  </div>
                  <button
                    onClick={handleCheckout}
                    className="px-5 py-2.5 rounded-2xl bg-gradient-to-r from-fuchsia-600 via-purple-600 to-cyan-500 hover:opacity-95 text-white text-xs font-extrabold shadow-lg shadow-fuchsia-600/30"
                  >
                    Bayar & Terbitkan Tiket
                  </button>
                </div>
              )}
            </div>
          </div>
        )}

        {/* ==================== MODAL E-TICKET QR CODE ==================== */}
        {activeQrTicket && (
          <div className="fixed inset-0 sm:absolute sm:rounded-[38px] z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-4">
            <div className="w-full max-w-[350px] rounded-3xl bg-[#13172d] border border-white/15 p-4 space-y-3 text-center shadow-2xl">
              <div className="flex items-center justify-between">
                <span className="text-[10px] font-mono text-cyan-300 font-bold">
                  {activeQrTicket.id}
                </span>
                <button
                  onClick={() => setActiveQrTicket(null)}
                  className="p-1 rounded-lg bg-white/10 hover:bg-white/20 text-white"
                  aria-label="Tutup QR"
                >
                  <X className="w-4 h-4" />
                </button>
              </div>

              <h3 className="text-sm font-extrabold text-white leading-snug">
                {activeQrTicket.concertTitle}
              </h3>
              <p className="text-[11px] text-slate-400">
                {activeQrTicket.tierName} × {activeQrTicket.qty} • {activeQrTicket.memberName}
              </p>

              {/* Visual QR Code Pattern */}
              <div className="p-4 rounded-2xl bg-white mx-auto w-44 h-44 flex flex-col items-center justify-center gap-2">
                <div className="grid grid-cols-5 gap-1 w-28 h-28">
                  {Array.from({ length: 25 }).map((_, idx) => {
                    const codeSum = activeQrTicket.id.charCodeAt(idx % activeQrTicket.id.length);
                    const filled = (idx + codeSum) % 2 === 0 || idx < 3 || idx === 20;
                    return (
                      <div
                        key={idx}
                        className={`rounded-[2px] ${filled ? 'bg-slate-950' : 'bg-transparent'}`}
                      />
                    );
                  })}
                </div>
                <span className="text-[9px] font-mono font-bold text-slate-700 tracking-tighter">
                  {activeQrTicket.qrCodeValue}
                </span>
              </div>

              <p className="text-[10px] text-slate-400">
                Tunjukkan QR ini di pintu masuk {activeQrTicket.venue} ({formatDateID(activeQrTicket.date)}).
              </p>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}

export default App;