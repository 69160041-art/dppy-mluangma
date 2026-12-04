"""Sanrio Card Gacha - เกมสุ่มการ์ดซานริโอบน Terminal
(แปลงมาจาก sanrio_cards.html)"""

import random
import time

# ---------- ค่าคงที่ ----------
START_COINS = 100
PULL_COST = 10          # ราคาต่อการสุ่ม 1 ครั้ง
MAX_MULTI = 10          # สุ่มได้สูงสุดครั้งละกี่ใบ
PITY_LIMIT = 10         # สุ่มไม่เจอ rare/super ครบ 10 ครั้ง -> ครั้งถัดไปการันตี
ANIM_DELAY = 0.4        # หน่วงเวลาตอนสุ่ม (วินาที) ตั้งเป็น 0 ถ้าไม่อยากรอ

# น้ำหนักความหายาก: ยิ่งเยอะยิ่งออกง่าย (รวมทั้งกลุ่ม แล้วหารเท่ากันในกลุ่ม)
RARITY_WEIGHT = {"common": 70, "rare": 25, "super": 5}
RARITY_LABEL = {"common": "ธรรมดา", "rare": "หายาก", "super": "หายากมาก"}
RARITY_ORDER = {"common": 0, "rare": 1, "super": 2}
SELL_PRICE = {"common": 3, "rare": 8, "super": 20}   # ราคาขายการ์ดซ้ำ

# ---------- ข้อมูล ----------
CARDS = [   # list ของ dict = แคตตาล็อกการ์ดทั้งหมด
    {"name": "Hello Kitty",       "emoji": "🎀", "desc": "ใจดี น่ารัก ชอบแอปเปิล",   "rarity": "common"},
    {"name": "My Melody",         "emoji": "🐰", "desc": "กระต่ายสีชมพู ใจดีมาก",    "rarity": "common"},
    {"name": "Cinnamoroll",       "emoji": "☁️", "desc": "ลูกสุนัขหูใหญ่ ลอยได้",     "rarity": "common"},
    {"name": "Pompompurin",       "emoji": "🍮", "desc": "สุนัขสีเหลือง ชอบพุดดิ้ง", "rarity": "common"},
    {"name": "Pochacco",          "emoji": "🐶", "desc": "สุนัขสปอร์ต ชอบวิ่ง",      "rarity": "common"},
    {"name": "Kuromi",            "emoji": "💜", "desc": "สาวสายซน หัวใจอบอุ่น",     "rarity": "rare"},
    {"name": "Keroppi",           "emoji": "🐸", "desc": "กบร่าเริง ชอบกระโดด",      "rarity": "rare"},
    {"name": "Badtz-Maru",        "emoji": "🐧", "desc": "เพนกวินจอมแสบ ปากแข็งแต่น่ารัก", "rarity": "rare"},
    {"name": "Hangyodon",         "emoji": "🐟", "desc": "ปลาตาโต ชอบทำท่าแปลกๆ",   "rarity": "rare"},
    {"name": "Little Twin Stars", "emoji": "⭐", "desc": "ฝาแฝดจากดาวบนฟ้า",         "rarity": "super"},
]

player = {"coins": START_COINS, "pity": 0}   # dict เก็บสถานะผู้เล่น
inventory = {}   # {ชื่อการ์ด: จำนวนที่มี}
history = []     # list ลำดับการ์ดที่สุ่มได้ทั้งหมด


# ---------- ฟังก์ชันช่วย ----------
def read_int(prompt, min_value, max_value):
    """รับเลขจำนวนเต็มในช่วงที่กำหนด วนถามจนถูกต้อง; Enter ว่าง = ยกเลิก (คืน None)"""
    while True:
        text = input(prompt).strip()
        if text == "":
            return None
        try:
            value = int(text)
        except ValueError:
            print("❌ กรุณากรอกตัวเลขจำนวนเต็มเท่านั้น (Enter เพื่อยกเลิก)")
            continue
        if value < min_value or value > max_value:
            print(f"❌ ต้องอยู่ระหว่าง {min_value} ถึง {max_value}")
            continue
        return value


def find_card(name):
    """หาการ์ดจากชื่อ (ไม่สนตัวพิมพ์เล็กใหญ่) คืน dict หรือ None"""
    for card in CARDS:
        if card["name"].lower() == name.strip().lower():
            return card
    return None


def pick_card(force_rare=False):
    """สุ่มการ์ด 1 ใบตามน้ำหนักความหายาก; force_rare=True จะสุ่มเฉพาะ rare/super"""
    pool = [c for c in CARDS if not force_rare or c["rarity"] != "common"]
    weights = []
    for card in pool:
        same = sum(1 for c in CARDS if c["rarity"] == card["rarity"])
        weights.append(RARITY_WEIGHT[card["rarity"]] / same)
    return random.choices(pool, weights=weights, k=1)[0]


def pull_once():
    """สุ่ม 1 ครั้ง (รวมระบบการันตี) อัปเดตคลัง/ประวัติ แล้วคืน (การ์ด, เป็นใบใหม่ไหม)"""
    guaranteed = player["pity"] >= PITY_LIMIT - 1
    card = pick_card(force_rare=guaranteed)
    if card["rarity"] == "common":
        player["pity"] += 1
    else:
        player["pity"] = 0
    is_new = card["name"] not in inventory
    inventory[card["name"]] = inventory.get(card["name"], 0) + 1
    history.append(card["name"])
    return card, is_new


def show_card(card, is_new=False):
    star = {"common": "", "rare": " 💎", "super": " 👑✨"}[card["rarity"]]
    tag = "  🆕" if is_new else ""
    print(f"  {card['emoji']} {card['name']} [{RARITY_LABEL[card['rarity']]}]{star}{tag}")
    print(f"     {card['desc']}")


# ---------- เมนูต่าง ๆ ----------
def gacha_menu():
    print(f"\n🪙 เหรียญของคุณ: {player['coins']}  (ครั้งละ {PULL_COST} เหรียญ)")
    n = read_int(f"สุ่มกี่ใบ (1-{MAX_MULTI}, Enter = ยกเลิก): ", 1, MAX_MULTI)
    if n is None:
        return
    cost = n * PULL_COST
    if cost > player["coins"]:                     # กฎ 1: เหรียญไม่พอ
        print(f"❌ เหรียญไม่พอ ต้องใช้ {cost} แต่มี {player['coins']}")
        return
    player["coins"] -= cost
    for symbol in ["🎁", "✨", "💫"]:
        print(f"กำลังสุ่ม {symbol}")
        time.sleep(ANIM_DELAY)
    print()
    for _ in range(n):
        card, is_new = pull_once()
        show_card(card, is_new)
    print(f"\n🪙 เหลือเหรียญ: {player['coins']}  | สุ่มต่อไปอีก "
          f"{max(PITY_LIMIT - player['pity'], 1)} ครั้งจะการันตี rare+")


def show_collection():
    print("\nเรียงตาม: 1) ความหายาก  2) ชื่อ A-Z  3) จำนวนที่มี")
    choice = input("เลือก (Enter = ความหายาก): ").strip()
    if choice == "2":
        cards = sorted(CARDS, key=lambda c: c["name"].lower())
    elif choice == "3":
        cards = sorted(CARDS, key=lambda c: inventory.get(c["name"], 0), reverse=True)
    else:
        cards = sorted(CARDS, key=lambda c: RARITY_ORDER[c["rarity"]], reverse=True)
    print(f"\n📖 สมุดสะสม ({len(inventory)}/{len(CARDS)} ใบ)")
    for card in cards:
        owned = inventory.get(card["name"], 0)
        if owned:
            print(f"  {card['emoji']} {card['name']:<18} [{RARITY_LABEL[card['rarity']]}] x{owned}")
        else:
            print(f"  ❔ ???                [{RARITY_LABEL[card['rarity']]}] ยังไม่มี")


def search_cards():
    keyword = input("คำค้นหาในชื่อ (Enter = ข้าม): ").strip().lower()
    rarity = input("ความหายาก common/rare/super (Enter = ข้าม): ").strip().lower()
    if rarity != "" and rarity not in RARITY_WEIGHT:
        print("❌ ความหายากไม่ถูกต้อง")
        return
    only_owned = input("เฉพาะที่มีแล้ว? (y/n, Enter = ทั้งหมด): ").strip().lower() == "y"
    results = []
    for card in CARDS:
        if keyword and keyword not in card["name"].lower():
            continue
        if rarity and card["rarity"] != rarity:
            continue
        if only_owned and card["name"] not in inventory:
            continue
        results.append(card)
    print(f"\nพบ {len(results)} ใบ")
    if not results:
        print("ไม่พบการ์ดที่ตรงเงื่อนไข")
    for card in results:
        print(f"  {card['emoji']} {card['name']} [{RARITY_LABEL[card['rarity']]}] "
              f"- มี {inventory.get(card['name'], 0)} ใบ")


def sell_duplicates():
    dups = {n: c for n, c in inventory.items() if c > 1}
    if not dups:                                   # กฎ 2: ไม่มีใบซ้ำให้ขาย
        print("❌ ยังไม่มีการ์ดซ้ำให้ขาย")
        return
    print("\n♻️ การ์ดซ้ำที่ขายได้ (เก็บไว้อย่างน้อย 1 ใบ):")
    for name, count in dups.items():
        card = find_card(name)
        print(f"  {card['emoji']} {name}: ขายได้ {count - 1} ใบ ใบละ {SELL_PRICE[card['rarity']]} เหรียญ")
    name = input("พิมพ์ชื่อการ์ดที่จะขาย (Enter = ยกเลิก): ").strip()
    if name == "":
        return
    card = find_card(name)
    if card is None or card["name"] not in inventory:   # กฎ 3: ไม่มีการ์ดนี้
        print("❌ คุณไม่มีการ์ดใบนี้")
        return
    sellable = inventory[card["name"]] - 1
    if sellable < 1:
        print("❌ ต้องเก็บไว้อย่างน้อย 1 ใบ ไม่มีใบซ้ำให้ขาย")
        return
    qty = read_int(f"ขายกี่ใบ (1-{sellable}): ", 1, sellable)
    if qty is None:
        return
    inventory[card["name"]] -= qty
    earned = qty * SELL_PRICE[card["rarity"]]
    player["coins"] += earned
    print(f"✅ ขาย {card['name']} x{qty} ได้ {earned} เหรียญ (รวม {player['coins']})")


def show_stats():
    total = len(history)
    print("\n📊 สถิติ")
    print(f"  เหรียญ: {player['coins']}")
    print(f"  สุ่มไปทั้งหมด: {total} ครั้ง")
    print(f"  สะสมได้: {len(inventory)}/{len(CARDS)} "
          f"({len(inventory) / len(CARDS) * 100:.0f}%)")
    if total == 0:
        print("  (ยังไม่มีประวัติการสุ่ม)")
        return
    pulled = {}                                    # นับจำนวนครั้งที่สุ่มได้แต่ละใบ
    by_rarity = {"common": 0, "rare": 0, "super": 0}
    for name in history:
        pulled[name] = pulled.get(name, 0) + 1
        by_rarity[find_card(name)["rarity"]] += 1
    top = max(pulled, key=pulled.get)
    print(f"  ได้บ่อยที่สุด: {top} ({pulled[top]} ครั้ง)")
    for rarity, count in by_rarity.items():
        print(f"  {RARITY_LABEL[rarity]}: {count} ครั้ง ({count / total * 100:.1f}%)")


# ---------- โปรแกรมหลัก ----------
def print_main_menu():
    print("\n===== 🎀 SANRIO CARD GACHA 🎀 =====")
    print(f"🪙 {player['coins']} เหรียญ")
    print("1. สุ่มการ์ด")
    print("2. สมุดสะสม")
    print("3. ค้นหาการ์ด")
    print("4. ขายการ์ดซ้ำ")
    print("5. สถิติ")
    print("6. ออกจากเกม")


def main():
    actions = {"1": gacha_menu, "2": show_collection, "3": search_cards,
               "4": sell_duplicates, "5": show_stats}
    while True:
        print_main_menu()
        choice = input("Choose: ").strip()
        if choice == "6":
            print("แล้วเจอกันใหม่นะ Goodbye! 🎀")
            break
        if choice in actions:
            actions[choice]()
        else:
            print("❌ กรุณาเลือก 1-6 เท่านั้น")


if __name__ == "__main__":
    try:
        main()
    except (EOFError, KeyboardInterrupt):
        print("\nGoodbye!")
