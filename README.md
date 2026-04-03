# -#!/data/data/com.termux/files/usr/bin/bash
# facebook_uid_harvester_2099.sh
# Architect Release v.99.12.1 – Termux native

# Install dependencies (run once)
pkg update -y && pkg install python jq curl -y
pip install requests cloudscraper

# Python scraper (embedded as heredoc)
cat << 'EOF' > $PREFIX/bin/fb_uid.py
#!/data/data/com.termux/files/usr/bin/python
import sys, re, json, cloudscraper

scraper = cloudscraper.create_scraper()
scraper.headers.update({"User-Agent": "Mozilla/5.0 (Linux; Android 14; Termux) FBHarvest/2099"})

def get_uid(username):
    if username.isdigit():
        return username
    url = f"https://mbasic.facebook.com/{username}"
    resp = scraper.get(url, allow_redirects=True)
    if "profile.php?id=" in resp.url:
        return resp.url.split("id=")[-1].split("&")[0]
    match = re.search(r'owner_id=(\d+)', resp.text)
    if match:
        return match.group(1)
    raise Exception("UID not found")

def get_friends(uid, limit=300):
    url = f"https://mbasic.facebook.com/profile.php?id={uid}&v=friends"
    resp = scraper.get(url)
    ids = re.findall(r'profile\.php\?id=(\d+)', resp.text)
    return list(dict.fromkeys(ids))[:limit]

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: fb_uid.py <username_or_uid>")
        sys.exit(1)
    uid = get_uid(sys.argv[1])
    print(f"[+] UID: {uid}")
    friends = get_friends(uid)
    print(f"[+] Friends: {len(friends)}")
    for fid in friends:
        print(fid)
EOF

chmod +x $PREFIX/bin/fb_uid.py

# Create wrapper with session save
cat << 'EOF' > $PREFIX/bin/fb-snatch
#!/data/data/com.termux/files/usr/bin/bash
echo "⚡ Facebook UID Harvester [2099 Termux Edition]"
read -p "Target username/UID: " target
fb_uid.py "$target" | tee -a fb_harvest_$(date +%s).log
EOF

chmod +x $PREFIX/bin/fb-snatch

echo "✅ Installation complete. Run: fb-snatch"
