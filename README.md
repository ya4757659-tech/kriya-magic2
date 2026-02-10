<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>គ្រីយ៉ា - វិជ្ជាអាគមដេញខ្មោចអាតូមិក V4</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Kantumruy+Pro:wght@400;700&display=swap');
        
        body {
            font-family: 'Kantumruy Pro', sans-serif;
            background: #0c0a09;
            color: #f5f5f4;
            margin: 0;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            background-image: radial-gradient(circle at center, #1c1917 0%, #0c0a09 100%);
        }

        .magic-card {
            background: rgba(28, 25, 23, 0.9);
            border: 2px solid #7c2d12;
            box-shadow: 0 0 50px rgba(124, 45, 18, 0.3);
            border-radius: 2.5rem;
            padding: 2.5rem;
            text-align: center;
            backdrop-filter: blur(10px);
            z-index: 50;
        }

        .ghost-particle {
            position: absolute;
            font-size: 2.5rem;
            pointer-events: none;
            z-index: 10;
            animation: ghost-float-up 3.5s linear forwards;
            opacity: 0;
            filter: drop-shadow(0 0 10px rgba(249, 115, 22, 0.6));
        }

        @keyframes ghost-float-up {
            0% { transform: translateY(100vh) rotate(0deg) scale(0.5); opacity: 0; }
            20% { opacity: 1; }
            80% { opacity: 0.8; }
            100% { transform: translateY(-120vh) rotate(360deg) scale(2); opacity: 0; }
        }

        .ritual-glow {
            animation: pulse-ritual 2s infinite;
        }

        @keyframes pulse-ritual {
            0%, 100% { box-shadow: 0 0 20px rgba(249, 115, 22, 0.2); border-color: #7c2d12; }
            50% { box-shadow: 0 0 50px rgba(249, 115, 22, 0.5); border-color: #f97316; }
        }

        .btn-magic {
            background: linear-gradient(135deg, #9a3412 0%, #ea580c 100%);
            box-shadow: 0 10px 20px rgba(0,0,0,0.5);
        }

        .btn-magic:disabled {
            filter: grayscale(1);
            cursor: not-allowed;
        }
    </style>
</head>
<body>

    <div class="w-full max-w-md px-6">
        <div class="magic-card ritual-glow border-t-8 border-t-orange-600">
            <div id="ghost-emoji" class="mb-6 text-7xl select-none transition-transform duration-500">👻</div>
            
            <h1 class="text-3xl font-black text-orange-500 mb-2 tracking-tighter uppercase">គ្រីយ៉ាអាតូមិក V4</h1>
            <p class="text-stone-400 text-[11px] mb-8 italic tracking-widest uppercase">The Final Ghost Buster</p>

            <div class="bg-black/50 p-6 rounded-3xl border border-stone-800 mb-6">
                <div class="flex items-center justify-center gap-2 mb-4">
                    <span id="indicator" class="w-2 h-2 bg-green-600 rounded-full animate-pulse"></span>
                    <span id="status" class="text-[9px] font-bold text-stone-500 uppercase tracking-widest">Ready to Chant</span>
                </div>

                <button id="cast-btn" onclick="startLongRitual()" class="btn-magic w-full text-white font-black py-5 rounded-2xl shadow-2xl flex items-center justify-center gap-3 text-lg transition-all active:scale-95">
                    <span id="btn-icon">🔥</span>
                    <span id="btn-text">សូត្របាលីរឿងវែង</span>
                </button>
            </div>

            <p class="text-[10px] text-stone-600 italic">សំឡេងនឹងត្រូវ Download ស្វ័យប្រវត្តិក្រោយសូត្រចប់</p>
        </div>
    </div>

    <script>
        const apiKey = "AIzaSyAwSe7eMMEQmpe9Bpn-ThD7kZM96cEPaKk";
        let audioCtx;
        let ghostInterval;

        function spawnGhost() {
            const ghost = document.createElement('div');
            ghost.className = 'ghost-particle';
            const icons = ['👻', '💀', '😱', '🩸', '🧿', '🦴'];
            ghost.innerHTML = icons[Math.floor(Math.random() * icons.length)];
            ghost.style.left = Math.random() * 100 + 'vw';
            ghost.style.animationDuration = (Math.random() * 2 + 2) + 's';
            document.body.appendChild(ghost);
            setTimeout(() => ghost.remove(), 4000);
        }

        async function startLongRitual() {
            const btn = document.getElementById('cast-btn');
            const btnText = document.getElementById('btn-text');
            const status = document.getElementById('status');
            const indicator = document.getElementById('indicator');
            const ghostIcon = document.getElementById('ghost-emoji');

            btn.disabled = true;
            btnText.textContent = "កំពុងរៀបចំពិធី...";
            status.textContent = "Detecting Entities...";
            indicator.className = "w-2 h-2 bg-red-600 rounded-full animate-ping";
            ghostIcon.style.transform = "scale(1.5) rotate(15deg)";

            if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            if (audioCtx.state === 'suspended') await audioCtx.resume();

            ghostInterval = setInterval(spawnGhost, 300);

            const longStorySSML = `
            <speak>
                <prosody rate="medium">
                    រាត្រីមួយដ៏សែនស្ងាត់ជ្រងំ នៅក្នុងភូមិដ៏ដាច់ស្រយាលមួយ <break time="500ms"/>
                    ស្រាប់តែមានសំឡេងយំយ៉ាងសោកសៅចេញពីផ្ទះបាយអ្នកមីងម៉ុច <break time="300ms"/>
                    <prosody pitch="+10%">"ហុឺៗៗ... ឃ្លានណាស់... ឃ្លានត្រីឆ្អើរណាស់..."</prosody>
                    <break time="600ms"/>
                    មីងម៉ុចស្រែកផ្អើលភូមិ៖ <prosody pitch="high" volume="loud">"ជួយផង! ខ្មោចលងយកត្រីឆ្អើរខ្ញុំអស់ហើយ!"</prosody>
                    <break time="600ms"/>
                    គ្រាប់នោះ លោកគ្រូគ្រីយ៉ាក៏បង្ហាញខ្លួន <break time="300ms"/> ក្នុងដៃកាន់បំពង់ស៊ីម៉ាំងម៉ូតូអាសង់កូរ៉េ ស៊េរីឆ្នាំកៅសិបប្រាំ <break time="300ms"/>
                    គាត់ចាប់ផ្តើមបញ្ឆេះម៉ូតូ <break time="200ms"/> <prosody pitch="low" rate="fast">"វ៉ឺតៗៗៗៗ ផូង!"</prosody> <break time="400ms"/>
                    រួចគាត់សូត្របាលីអាតូមិកថា៖ 
                    <break time="500ms"/>
                    "នមោ អាសង់ <break time="200ms"/> កៅសិបប្រាំ <break time="200ms"/> កូរ៉េពិតៗ <break time="200ms"/> ស្វាហាប់!"
                    <break time="600ms"/>
                    ផ្សែងហុយទ្រលោមពេញផ្ទះបាយ <break time="400ms"/> ខ្មោចនោះស្រាប់តែថប់ដង្ហើមអាតូម <break time="300ms"/> ហោះចេញមកទាំងក្អកខកផ្សែង៖
                    <break time="500ms"/>
                    <prosody pitch="-10%" rate="medium">"លោកគ្រូអើយឈប់ទៅ! បាលីលោកគ្រូមិនអីទេ តែផ្សែងម៉ូតូលោកគ្រូធ្វើឱ្យខ្ញុំចង់ស្លាប់ម្តងទៀតហើយ!"</prosody>
                    <break time="700ms"/>
                    លោកគ្រូគ្រីយ៉ាសើចក្អាកក្អាយ <break time="300ms"/> "ហាហា! ខ្មោចសម័យឌីជីថល ត្រូវតែប៉ះអាគមអាតូមិកអាសង់កូរ៉េបែបហ្នឹងឯង!"
                    <break time="600ms"/>
                    អ្នកភូមិត្រេកអរ <break time="200ms"/> រួចនាំគ្នាទាញយកសំឡេងមន្តអាគមនេះទុកក្នុងទូរស័ព្ទរៀងៗខ្លួនតែម្តងទៅ!
                </prosody>
            </speak>`;

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: longStorySSML }] }],
                        generationConfig: {
                            responseModalities: ["AUDIO"],
                            speechConfig: { voiceConfig: { prebuiltVoiceConfig: { voiceName: "Kore" } } }
                        }
                    })
                });

                const data = await response.json();
                const audioPart = data.candidates[0].content.parts.find(p => p.inlineData);
                const base64Audio = audioPart.inlineData.data;
                const bytes = new Uint8Array(atob(base64Audio).split("").map(c => c.charCodeAt(0)));

                // PCM16 to WAV conversion
                const wavHeader = new ArrayBuffer(44);
                const view = new DataView(wavHeader);
                view.setUint32(0, 0x52494646, false); 
                view.setUint32(4, 36 + bytes.length, true);
                view.setUint32(8, 0x57415645, false);
                view.setUint32(12, 0x666d7420, false);
                view.setUint32(16, 16, true);
                view.setUint16(20, 1, true);
                view.setUint16(22, 1, true);
                view.setUint32(24, 24000, true);
                view.setUint32(28, 48000, true);
                view.setUint16(32, 2, true);
                view.setUint16(34, 16, true);
                view.setUint32(36, 0x64617461, false);
                view.setUint32(40, bytes.length, true);

                const blob = new Blob([wavHeader, bytes], { type: 'audio/wav' });
                const audioBuffer = await blob.arrayBuffer();
                const decodedBuffer = await audioCtx.decodeAudioData(audioBuffer);
                
                status.textContent = "Chanting Now...";
                indicator.className = "w-2 h-2 bg-orange-600 rounded-full animate-pulse";
                
                playWithEffect(decodedBuffer);

                // Auto download
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = "Kriya_Atomic_Story_V4.wav";
                a.click();

                setTimeout(() => {
                    clearInterval(ghostInterval);
                    btn.disabled = false;
                    btnText.textContent = "សូត្របាលីម្តងទៀត";
                    status.textContent = "Ghosts Banished!";
                    indicator.className = "w-2 h-2 bg-green-600 rounded-full";
                    ghostIcon.style.transform = "scale(1) rotate(0deg)";
                }, decodedBuffer.duration * 1000);

            } catch (err) {
                console.error(err);
                clearInterval(ghostInterval);
                btn.disabled = false;
                btnText.textContent = "ព្យាយាមម្តងទៀត";
                status.textContent = "Ritual Failed!";
            }
        }

        async function playWithEffect(buffer) {
            const source = audioCtx.createBufferSource();
            source.buffer = buffer;
            const reverb = audioCtx.createConvolver();
            const impulseLength = audioCtx.sampleRate * 2;
            const impulse = audioCtx.createBuffer(2, impulseLength, audioCtx.sampleRate);
            for (let i = 0; i < 2; i++) {
                let channelData = impulse.getChannelData(i);
                for (let j = 0; j < impulseLength; j++) {
                    channelData[j] = (Math.random() * 2 - 1) * Math.pow(1 - j / impulseLength, 2);
                }
            }
            reverb.buffer = impulse;
            const dryGain = audioCtx.createGain();
            const wetGain = audioCtx.createGain();
            dryGain.gain.value = 1.0;
            wetGain.gain.value = 0.2;
            source.connect(dryGain);
            dryGain.connect(audioCtx.destination);
            source.connect(reverb);
            reverb.connect(wetGain);
            wetGain.connect(audioCtx.destination);
            source.start();
        }
    </script>
</body>
</html># kriya-magic2
