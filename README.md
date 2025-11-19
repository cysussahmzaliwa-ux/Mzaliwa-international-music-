<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mzaliwa International Music - Mzaliwa (The Born One)</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Setup for Inter font and smooth scrolling */
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }
        /* Custom styles for background and effects */
        .music-card-bg {
            background-color: rgba(255, 255, 255, 0.05); /* Slightly transparent white for a frosted glass effect */
            backdrop-filter: blur(5px);
            -webkit-backdrop-filter: blur(5px);
        }
        .text-gradient {
            background-image: linear-gradient(45deg, #10b981, #3b82f6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            color: transparent;
        }
        /* Styling for the HTML5 audio player */
        .audio-player-container audio {
            width: 100%;
            height: 40px;
            background: #2d3748; /* dark gray */
            border-radius: 9999px; /* rounded-full */
        }
        .audio-player-container audio::-webkit-media-controls-panel {
            background-color: #10b981; /* emerald-500 */
        }
        .audio-player-container audio::-webkit-media-controls-play-button,
        .audio-player-container audio::-webkit-media-controls-current-time-display,
        .audio-player-container audio::-webkit-media-controls-time-remaining-display {
            color: #ffffff;
        }
    </style>
</head>
<body class="bg-gray-900 text-white min-h-screen">

    <!-- Mobile Menu Toggle (JavaScript handles the open/close) -->
    <div id="mobile-menu" class="fixed inset-0 bg-gray-900 z-50 transform -translate-x-full transition-transform duration-300 md:hidden">
        <div class="p-6 flex justify-end">
            <button onclick="toggleMobileMenu()" class="text-white text-3xl">&times;</button>
        </div>
        <nav class="flex flex-col items-center space-y-8 mt-12">
            <a href="#home" onclick="toggleMobileMenu()" class="text-2xl hover:text-emerald-400 transition duration-300">Home</a>
            <a href="#music" onclick="toggleMobileMenu()" class="text-2xl hover:text-emerald-400 transition duration-300">Music</a>
            <a href="#bio" onclick="toggleMobileMenu()" class="text-2xl hover:text-emerald-400 transition duration-300">Bio</a>
            <a href="#contact" onclick="toggleMobileMenu()" class="text-2xl hover:text-emerald-400 transition duration-300">Contact</a>
        </nav>
    </div>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-gray-900/90 backdrop-blur-sm shadow-lg">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            <!-- Logo/Site Title -->
            <a href="#home" class="text-2xl font-extrabold tracking-tight text-gradient">
                Mzaliwa Int. Music
            </a>

            <!-- Desktop Navigation -->
            <nav class="hidden md:flex space-x-8">
                <a href="#home" class="text-gray-300 hover:text-emerald-400 transition duration-200 text-lg font-medium">Home</a>
                <a href="#music" class="text-gray-300 hover:text-emerald-400 transition duration-200 text-lg font-medium">Music</a>
                <a href="#bio" class="text-gray-300 hover:text-emerald-400 transition duration-200 text-lg font-medium">Bio</a>
                <a href="#contact" class="text-gray-300 hover:text-emerald-400 transition duration-200 text-lg font-medium">Contact</a>
            </nav>

            <!-- Mobile Menu Button -->
            <button onclick="toggleMobileMenu()" class="md:hidden p-2 rounded-lg hover:bg-gray-800 transition duration-200">
                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
            </button>
        </div>
    </header>

    <main class="max-w-7xl mx-auto">
        
        <!-- 1. Hero Section -->
        <section id="home" class="relative pt-24 pb-16 px-4 sm:px-6 lg:px-8 text-center min-h-[70vh] flex flex-col justify-center items-center">
            <!-- Background Image: Using LOVE GAME cover -->
            <!-- *** RELATIVE PATH FIX *** -->
            <div class="absolute inset-0 bg-cover bg-center opacity-10" style="background-image: url('./1000076456.jpg');"></div>
            <div class="relative z-10">
                <h1 class="text-4xl sm:text-6xl lg:text-8xl font-black mb-4 leading-tight">
                    <span class="text-gradient">Mzaliwa</span>
                </h1>
                <p class="text-xl sm:text-2xl text-gray-400 mb-8 font-light">
                    (The Born One)
                </p>
                <p class="max-w-3xl mx-auto text-lg text-gray-300 mb-10">
                    Blending vibrant global rhythms with soulful lyrics. Experience the sound that knows no borders.
                </p>
                <a href="#music" class="inline-block px-8 py-3 bg-emerald-600 text-white text-lg font-semibold rounded-full shadow-lg hover:bg-emerald-500 transition duration-300 transform hover:scale-105 active:scale-95">
                    Listen to the Latest Single
                </a>
            </div>
        </section>

        <!-- 2. Music Section -->
        <section id="music" class="py-16 px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl sm:text-4xl font-bold text-center mb-12 border-b border-emerald-600 pb-4 max-w-lg mx-auto">Latest Releases</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                
                <!-- Track 1: FEATURED TRACK - MR. PRESIDENT -->
                <div class="music-card-bg p-6 rounded-xl shadow-2xl border border-gray-700/50 hover:border-emerald-500 transition duration-300 group md:col-span-1">
                    <h3 class="text-xl font-semibold mb-3 text-emerald-400 text-center">Featured Track: Mr. President</h3>
                    
                    <!-- Album Art for Featured Track -->
                    <!-- *** RELATIVE PATH FIX *** -->
                    <div class="w-full h-48 rounded-lg mb-4 flex items-center justify-center overflow-hidden">
                         <img src="./1000076456.jpg" alt="Album Art LOVE GAME" class="w-full h-full object-cover">
                    </div>

                    <!-- HTML5 Audio Player -->
                    <div class="audio-player-container mt-4">
                        <!-- *** RELATIVE PATH FIX *** -->
                        <audio controls src="./CYS Ussah_Mr president(prod. @Struktic Rain_Ne x Mikango) (1) (2).mp3">
                            Your browser does not support the audio element.
                        </audio>
                    </div>

                    <p class="text-sm text-gray-400 mt-4 text-center">
                        Prod. by @Struktic Rain x Mikango.
                    </p>
                </div>

                <!-- Track 2: Ndidalitseni (Album Art from uploaded file) -->
                <div class="music-card-bg p-6 rounded-xl shadow-2xl border border-gray-700/50 hover:border-emerald-500 transition duration-300 group">
                    <!-- *** RELATIVE PATH FIX *** -->
                    <div class="w-full h-48 rounded-lg mb-4 flex items-center justify-center overflow-hidden">
                         <img src="./1000075763.jpg" alt="Album Art Ndidalitseni" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <h3 class="text-xl font-semibold mb-1 text-emerald-400">Ndidalitseni</h3>
                    <p class="text-sm text-gray-400 mb-4">Single (2024)</p>
                    <a href="#" class="block text-center py-2 bg-emerald-600 rounded-full hover:bg-emerald-500 transition duration-300" target="_blank">
                        Stream on Spotify/YouTube (Link Needed)
                    </a>
                </div>

                <!-- Track 3: SACRIFICE (Album Art from uploaded file) -->
                <div class="music-card-bg p-6 rounded-xl shadow-2xl border border-gray-700/50 hover:border-emerald-500 transition duration-300 group">
                    <!-- *** RELATIVE PATH FIX *** -->
                    <div class="w-full h-48 rounded-lg mb-4 flex items-center justify-center overflow-hidden">
                        <img src="./1000074315.jpg" alt="Album Art Sacrifice" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <h3 class="text-xl font-semibold mb-1 text-emerald-400">SACRIFICE</h3>
                    <p class="text-sm text-gray-400 mb-4">Single (2025)</p>
                    <a href="#" class="block text-center py-2 bg-emerald-600 rounded-full hover:bg-emerald-500 transition duration-300" target="_blank">
                        Stream on Spotify/YouTube (Link Needed)
                    </a>
                </div>
            </div>
        </section>

        <!-- 3. Bio Section -->
        <section id="bio" class="py-16 px-4 sm:px-6 lg:px-8 bg-gray-800/50 rounded-lg mt-12 mb-12">
            <h2 class="text-3xl sm:text-4xl font-bold text-center mb-12 text-emerald-400">About Mzaliwa</h2>

            <div class="md:flex md:space-x-12 items-center">
                <div class="md:w-1/3 mb-8 md:mb-0 flex justify-center">
                    <!-- Profile Picture: Using 1000076456.jpg as a clean, centered shot -->
                    <!-- *** RELATIVE PATH FIX *** -->
                    <img src="./1000076456.jpg" alt="Mzaliwa Profile Picture" class="w-64 h-64 object-cover rounded-full border-4 border-emerald-600 shadow-xl">
                </div>
                <div class="md:w-2/3 space-y-6 text-gray-300 text-lg leading-relaxed">
                    <p>
                        **Mzaliwa (The Born One)** is the embodiment of global fusion music. Born with a passion for storytelling through sound, Mzaliwa's work effortlessly bridges continents, weaving together traditional African polyrhythms with contemporary R&B, jazz, and soul structures.
                    </p>
                    <p>
                        The name 'Mzaliwa' reflects a profound connection to roots and rebirth—the constant evolution required to create truly timeless art. His international appeal stems from his ability to explore universal themes of identity, struggle, and joy, all set to a backdrop of meticulously crafted and uplifting instrumentation.
                    </p>
                    <p>
                        From packed concert halls in London to intimate acoustic sessions in Nairobi, Mzaliwa continues to captivate audiences worldwide. Stay tuned for new projects and tour dates!
                    </p>
                </div>
            </div>
        </section>

        <!-- 4. Contact/Socials Section -->
        <section id="contact" class="py-16 px-4 sm:px-6 lg:px-8 text-center">
            <h2 class="text-3xl sm:text-4xl font-bold mb-8 text-gradient">Connect with Mzaliwa</h2>
            <p class="text-xl text-gray-300 mb-12">
                Follow "The Born One" across all platforms and join the international community.
            </p>

            <div class="flex justify-center space-x-6 text-3xl mb-12">
                
                <!-- FACEBOOK LINK CONFIRMED -->
                <a href="https://www.facebook.com/share/r/1GfNpeEwnm/" target="_blank" class="text-emerald-400 hover:text-emerald-300 transition duration-200" title="Facebook">
                    <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path d="M22.675 0h-21.35c-.739 0-1.325.586-1.325 1.325v21.35c0 .739.586 1.325 1.325 1.325h11.472v-9.378h-3.132v-3.72h3.132v-2.735c0-3.1 1.894-4.8 4.654-4.8 1.332 0 2.476.1 2.813.145v3.23l-1.914.001c-1.488 0-1.776.708-1.776 1.742v2.28h3.58l-.513 3.72h-3.067v9.378h6.107c.739 0 1.325-.586 1.325-1.325V1.325c0-.739-.586-1.325-1.325-1.325z"/>
                    </svg>
                </a>
                
                <!-- SPOTIFY LINK ASSUMED FROM HANDLE -->
                <a href="https://open.spotify.com/artist/mzaliwa.music" target="_blank" class="text-emerald-400 hover:text-emerald-300 transition duration-200" title="Spotify">
                    <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path d="M12 0c6.627 0 12 5.373 12 12s-5.373 12-12 12S0 18.627 0 12 5.373 0 12 0zm5.176 17.587c-.235-.295-.694-.383-1.028-.186-2.126 1.25-4.721 1.5-7.701.815-.367-.082-.716.14-.798.507-.082.367.14.716.507.798 3.32.744 6.27.424 8.796-1.077.34-.202.43-.653.197-.946zM18.89 15.17c-.302-.375-.823-.483-1.218-.283-2.738 1.41-6.198 1.76-9.521.942-.432-.108-.838.163-.946.595-.108.432.163.838.595.946 3.73.916 7.666.495 10.74-1.107.397-.202.505-.72.208-1.093zM19.98 12.384c-.37-.457-.993-.56-1.468-.316-3.325 1.75-7.75 2.22-11.838 1.157-.502-.132-.962.2-.132.697.132.502.697.962.502.132 4.606 1.092 9.535.597 13.313-1.554.473-.242.577-.864.195-1.32z"/>
                    </svg>
                </a>
                
                <!-- INSTAGRAM LINK UPDATED -->
                <a href="https://instagram.com/mzaliwa.music" target="_blank" class="text-emerald-400 hover:text-emerald-300 transition duration-200" title="Instagram">
                    <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path d="M12 0C8.74 0 8.355.016 7.054.072 5.753.128 4.708.276 3.732.617 2.766.958 1.931 1.474 1.192 2.213S.958 2.766.617 3.732c-.34 1.054-.488 2.37-.534 3.756C.016 8.355 0 8.74 0 12s.016 3.645.072 4.946c.056 1.3.204 2.345.545 3.321.34 1.066.856 1.897 1.595 2.636s1.57 1.255 2.636 1.595c.976.34 2.15.488 3.528.534 1.35.056 1.734.072 4.946.072s3.645-.016 4.946-.072c1.3-.056 2.345-.204 3.321-.545 1.066-.34 1.897-.856 2.636-1.595s1.255-1.57 1.595-2.636c.34-.976.488-2.15.534-3.528.056-1.35.072-1.734.072-4.946s-.016-3.645-.072-4.946c-.056-1.3-.204-2.345-.545-3.321-.34-1.066-.856-1.897-1.595-2.636S20.766.958 19.7.617C18.724.276 17.608.128 16.23.072 14.93.016 14.545 0 12 0zm0 18a6 6 0 1 1 0-12 6 6 0 0 1 0 12zm7.981-10.875c0-1.036-.84-1.875-1.875-1.875s-1.875.84-1.875 1.875S15.07 9.13 16.105 9.13s1.875-.84 1.875-1.875zM12 7a5 5 0 1 0 0 10 5 5 0 0 0 0-10z"/>
                    </svg>
                </a>
                
                <!-- YOUTUBE LINK CONFIRMED -->
                <a href="https://youtube.com/@mzaliwacysussah6530" target="_blank" class="text-emerald-400 hover:text-emerald-300 transition duration-200" title="YouTube">
                    <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path d="M23.498 6.186a3.02 3.02 0 0 0-2.122-2.122c-1.898-.517-9.495-.517-9.495-.517s-7.597 0-9.495.517a3.02 3.02 0 0 0-2.122 2.122c-.517 1.898-.517 5.696-.517 5.696s0 3.798.517 5.696a3.02 3.02 0 0 0 2.122 2.122c1.898.517 9.495.517 9.495.517s7.597 0 9.495-.517a3.02 3.02 0 0 0 2.122-2.122c.517-1.898.517-5.696.517-5.696s0-3.798-.517-5.696zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
                    </svg>
                </a>
            </div>

            <!-- Contact Form Placeholder -->
            <form class="max-w-lg mx-auto p-6 bg-gray-800/50 rounded-xl shadow-inner border border-gray-700">
                <p class="text-xl font-semibold mb-6">Send a Message</p>
                <div class="space-y-4">
                    <input type="text" placeholder="Your Name" class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 transition duration-200" required>
                    <input type="email" placeholder="Your Email" class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 transition duration-200" required>
                    <textarea placeholder="Your Message or Booking Inquiry" rows="4" class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 transition duration-200" required></textarea>
                    <button type="submit" class="w-full p-3 bg-emerald-600 text-white font-bold rounded-lg hover:bg-emerald-500 transition duration-300 transform active:scale-98">
                        Send Message
                    </button>
                </div>
            </form>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 border-t border-gray-800 mt-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 text-center text-gray-500 text-sm">
            <p>&copy; <span id="current-year"></span> Mzaliwa International Music. All Rights Reserved. | Designed for GitHub Hosting</p>
        </div>
    </footer>

    <script>
        // Set the current year for the copyright
        document.getElementById('current-year').textContent = new Date().getFullYear();

        // Mobile menu toggle function
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            if (menu.classList.contains('-translate-x-full')) {
                menu.classList.remove('-translate-x-full');
            } else {
                menu.classList.add('-translate-x-full');
            }
        }
    </script>

</body>
</html>

