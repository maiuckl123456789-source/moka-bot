#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
بوت شوب تليجرام - ملف واحد بيشتغل لوحده.

المنتجات بتتخزن في ملف products.json جنب الملف ده (البوت بيعمله أول مرة لوحده).
الطلبات بتتخزن في ملف shop.db جنب الملف ده.

المكتبة المطلوبة:
    pip install python-telegram-bot
"""

import json
import logging
import os
import sqlite3
from datetime import datetime, timedelta, timezone

try:
    from zoneinfo import ZoneInfo
except ImportError:  # بايثون قديم
    ZoneInfo = None

from telegram import InlineKeyboardButton, InlineKeyboardMarkup, Update
from telegram.ext import (
    Application,
    CallbackQueryHandler,
    CommandHandler,
    ContextTypes,
    ConversationHandler,
    MessageHandler,
    filters,
)

# ======================================================================
# 1) الإعدادات - عدّل الجزء ده بس
# ======================================================================

# كل إعداد هنا بيتقرأ من "Environment Variables" بتاعة السيرفر لو موجودة،
# ولو مش موجودة بيرجع للقيمة اللي مكتوبة تحت. يعني تقدر تسيب الملف زي ما هو
# وتحط التوكن والـ ID من لوحة الاستضافة (Railway مثلاً)، وميتحطوش في الملف خالص.
def _env(name, default=""):
    value = os.environ.get(name)
    if value is None or not value.strip():
        return default
    return value.strip()


def _env_int(name, default):
    raw = _env(name, "")
    if not raw:
        return default
    try:
        return int(raw)
    except ValueError:
        print("قيمة " + name + " لازم تكون رقم. القيمة اللي وصلت: " + raw)
        return default


# التوكن اللي هتجيبه من BotFather
BOT_TOKEN = _env("BOT_TOKEN", "حط_التوكن_هنا")

# الـ ID بتاعك انت (رقم). ده اللي هيوصله الطلبات.
# بتجيبه من حساب الأدمن نفسه: افتح البوت من الحساب ده وابعت /id
ADMIN_ID = _env_int("ADMIN_ID", 0)

# اسم المتجر
SHOP_NAME = _env("SHOP_NAME", "MOKA STORE")

# العملة
CURRENCY = _env("CURRENCY", "ج.م")

# بيانات الدفع اللي بتظهر للعميل
# (لو حطيتها في Environment Variables اكتب \n مكان سطر جديد)
PAYMENT_INFO = _env(
    "PAYMENT_INFO",
    "فودافون كاش: 01000000000 (باسم محمد ...)\n"
    "إنستاباي: moka@instapay",
).replace("\\n", "\n")

# حساب الدعم اللي بيظهر للعميل لو عايز يكلمك
SUPPORT_CONTACT = _env("SUPPORT_CONTACT", "@MOKASTORE11")

# التوقيت اللي بتظهر بيه الطلبات
TIMEZONE = _env("TIMEZONE", "Africa/Cairo")

# أقصى كمية في الطلب الواحد
MAX_QTY = _env_int("MAX_QTY", 10)

# مكان ملفات البيانات (products.json و shop.db).
# سيبه فاضي لو بتشغل البوت على جهازك أو على سيرفر عادي.
# لو على استضافة فيها قرص دائم (Volume) زي Railway، حط مساره: "/data"
DATA_DIR = _env("DATA_DIR", "")

# ======================================================================
# 2) إعدادات الملفات - مش محتاج تغيرها
# ======================================================================

def resolve_base_dir():
    """مكان ملفات البيانات: DATA_DIR لو متحدد، وإلا جنب ملف البوت."""
    chosen = (DATA_DIR or "").strip() if isinstance(DATA_DIR, str) else ""
    if chosen:
        return chosen
    return os.path.dirname(os.path.abspath(__file__))


BASE_DIR = resolve_base_dir()
CATALOG_FILE = os.path.join(BASE_DIR, "products.json")
DB_FILE = os.path.join(BASE_DIR, "shop.db")
logging.basicConfig(
    format="%(asctime)s - %(levelname)s - %(message)s",
    level=logging.INFO,
)
logging.getLogger("httpx").setLevel(logging.WARNING)
log = logging.getLogger("shop-bot")

# حالات المحادثة
S_QTY = "qty"
S_CONFIRM = "confirm"
S_RECEIPT = "receipt"

A_NAME = "a_name"
A_CATEGORY = "a_category"
A_PRICE = "a_price"
A_DESC = "a_desc"
A_STOCK = "a_stock"

E_PICK = "e_pick"
E_FIELD = "e_field"
E_VALUE = "e_value"

D_PICK = "d_pick"
D_CONFIRM = "d_confirm"

SAMPLE_CATALOG = {
    "products": [
        {
            "id": "p1",
            "category": "إكسسوارات",
            "name": "ساعة يد",
            "price": 350,
            "description": "ساعة ستانلس، لون أسود.",
            "stock": 5,
        },
        {
            "id": "p2",
            "category": "إكسسوارات",
            "name": "كفر موبايل",
            "price": 120,
            "description": "كفر سيليكون لكل الموديلات.",
            "stock": 20,
        },
        {
            "id": "p3",
            "category": "ملابس",
            "name": "تيشيرت قطن",
            "price": 250,
            "description": "قطن 100%، مقاسات M و L و XL.",
            "stock": 8,
        },
    ]
}


# ======================================================================
# 3) أدوات مساعدة
# ======================================================================


def money(value):
    """شكل السعر: 350 أو 349.50"""
    try:
        v = float(value)
    except (TypeError, ValueError):
        return str(value)
    if abs(v - round(v)) < 0.005:
        return "{:,}".format(int(round(v)))
    return "{:,.2f}".format(v)


def now_text():
    """التاريخ والوقت بتوقيت القاهرة"""
    try:
        if ZoneInfo is not None:
            tz = ZoneInfo(TIMEZONE)
        else:
            raise RuntimeError("no zoneinfo")
    except Exception:
        tz = timezone(timedelta(hours=2))
    return datetime.now(tz).strftime("%Y-%m-%d %H:%M")


def is_admin(user):
    return user is not None and user.id == ADMIN_ID


# ======================================================================
# 4) المنتجات (products.json)
# ======================================================================


def save_catalog(data):
    tmp = CATALOG_FILE + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    os.replace(tmp, CATALOG_FILE)


def load_catalog():
    if not os.path.exists(CATALOG_FILE):
        save_catalog(SAMPLE_CATALOG)
    with open(CATALOG_FILE, "r", encoding="utf-8") as f:
        data = json.load(f)
    if isinstance(data, list):
        data = {"products": data}
    if not isinstance(data, dict) or not isinstance(data.get("products"), list):
        raise ValueError(
            "ملف products.json غلط: لازم يكون فيه مفتاح اسمه products ومحتواه قايمة."
        )
    return data


def all_products(data=None):
    if data is None:
        data = load_catalog()
    return [p for p in data["products"] if isinstance(p, dict)]


def get_product(pid):
    for p in all_products():
        if str(p.get("id")) == str(pid):
            return p
    return None


def category_of(p):
    name = (p.get("category") or "منتجات").strip()
    return name or "منتجات"


def category_names(data=None):
    out = []
    for p in all_products(data):
        c = category_of(p)
        if c not in out:
            out.append(c)
    return out


def stock_of(p):
    try:
        return int(p.get("stock", 0))
    except (TypeError, ValueError):
        return 0


def price_of(p):
    try:
        return float(p.get("price", 0))
    except (TypeError, ValueError):
        return 0.0


def next_product_id(data=None):
    if data is None:
        data = load_catalog()
    biggest = 0
    for p in all_products(data):
        pid = str(p.get("id", ""))
        if pid.startswith("p") and pid[1:].isdigit():
            biggest = max(biggest, int(pid[1:]))
    return "p{}".format(biggest + 1)


def take_from_stock(pid, qty):
    """ينقص من المخزون لو فيه كفاية. بيرجع True لو نجح."""
    data = load_catalog()
    for p in data["products"]:
        if str(p.get("id")) == str(pid):
            have = stock_of(p)
            if have < qty:
                return False
            p["stock"] = have - qty
            save_catalog(data)
            return True
    return False


# ======================================================================
# 5) قاعدة البيانات (shop.db)
# ======================================================================


def connect():
    conn = sqlite3.connect(DB_FILE)
    conn.row_factory = sqlite3.Row
    return conn


def init_db():
    conn = connect()
    try:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS orders (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                username TEXT,
                full_name TEXT,
                product_id TEXT,
                product_name TEXT,
                unit_price REAL NOT NULL,
                qty INTEGER NOT NULL,
                total REAL NOT NULL,
                status TEXT NOT NULL,
                receipt_file_id TEXT,
                receipt_kind TEXT DEFAULT 'photo',
                created_at TEXT NOT NULL
            )
            """
        )
        # ترقية بسيطة لو الملف قديم
        try:
            conn.execute(
                "ALTER TABLE orders ADD COLUMN receipt_kind TEXT DEFAULT 'photo'"
            )
        except sqlite3.OperationalError:
            pass
        conn.commit()
    finally:
        conn.close()


def create_order(user, product, qty, receipt_file_id, receipt_kind="photo"):
    unit = price_of(product)
    total = unit * qty
    conn = connect()
    try:
        cur = conn.execute(
            "INSERT INTO orders (user_id, username, full_name, product_id, product_name,"
            " unit_price, qty, total, status, receipt_file_id, receipt_kind, created_at)"
            " VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)",
            (
                user.id,
                user.username or "",
                user.full_name or "",
                str(product.get("id")),
                product.get("name", ""),
                unit,
                qty,
                total,
                "pending",
                receipt_file_id,
                receipt_kind,
                now_text(),
            ),
        )
        conn.commit()
        return cur.lastrowid
    finally:
        conn.close()


def get_order(order_id):
    conn = connect()
    try:
        row = conn.execute("SELECT * FROM orders WHERE id = ?", (order_id,)).fetchone()
        return dict(row) if row is not None else None
    finally:
        conn.close()


def set_status(order_id, status):
    conn = connect()
    try:
        conn.execute("UPDATE orders SET status = ? WHERE id = ?", (status, order_id))
        conn.commit()
    finally:
        conn.close()


def orders_with_status(status, limit=20):
    conn = connect()
    try:
        rows = conn.execute(
            "SELECT * FROM orders WHERE status = ? ORDER BY id ASC LIMIT ?",
            (status, limit),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


STATUS_AR = {
    "pending": "مستني موافقة",
    "approved": "مقبول",
    "rejected": "مرفوض",
}


# ======================================================================
# 6) الكيبوردات
# ======================================================================


def categories_kb():
    cats = category_names()
    if not cats:
        return None
    rows = [[InlineKeyboardButton(c, callback_data="cat:{}".format(i))] for i, c in enumerate(cats)]
    return InlineKeyboardMarkup(rows)


def products_kb(cat_index):
    cats = category_names()
    if not (0 <= cat_index < len(cats)):
        return None
    wanted = cats[cat_index]
    rows = []
    for p in all_products():
        if category_of(p) != wanted:
            continue
        have = stock_of(p)
        label = "{} - {} {}".format(p.get("name", ""), money(price_of(p)), CURRENCY)
        if have <= 0:
            label = "خلص: " + label
        rows.append(
            [InlineKeyboardButton(label[:60], callback_data="prod:{}".format(p.get("id")))]
        )
    rows.append([InlineKeyboardButton("رجوع", callback_data="back:cats")])
    return InlineKeyboardMarkup(rows)


def qty_kb(pid, have):
    top = min(MAX_QTY, max(have, 0))
    if top < 1:
        return None
    buttons = [
        InlineKeyboardButton(str(n), callback_data="qty:{}:{}".format(pid, n))
        for n in range(1, top + 1)
    ]
    rows = [buttons[i : i + 5] for i in range(0, len(buttons), 5)]
    rows.append([InlineKeyboardButton("رجوع", callback_data="back:cats")])
    return InlineKeyboardMarkup(rows)


def order_caption(order):
    return (
        "طلب جديد #{}\n\n"
        "المنتج: {}\n"
        "الكمية: {}\n"
        "سعر الوحدة: {} {}\n"
        "الإجمالي: {} {}\n\n"
        "العميل: {}\n"
        "اليوزر: @{}\n"
        "ID: {}\n"
        "الوقت: {}".format(
            order["id"],
            order["product_name"],
            order["qty"],
            money(order["unit_price"]),
            CURRENCY,
            money(order["total"]),
            CURRENCY,
            order["full_name"] or "-",
            order["username"] or "-",
            order["user_id"],
            order["created_at"],
        )
    )


def decision_kb(order_id):
    return InlineKeyboardMarkup(
        [
            [
                InlineKeyboardButton("موافقة", callback_data="adm:a:{}".format(order_id)),
                InlineKeyboardButton("رفض", callback_data="adm:r:{}".format(order_id)),
            ]
        ]
    )


async def send_order_to_admin(context, order):
    """بيبعت الطلب للأدمن مع صورة الإيصال وزرارات الموافقة."""
    caption = order_caption(order)
    kb = decision_kb(order["id"])
    kind = order.get("receipt_kind") or "photo"
    try:
        if kind == "document":
            await context.bot.send_document(
                chat_id=ADMIN_ID,
                document=order["receipt_file_id"],
                caption=caption,
                reply_markup=kb,
            )
        else:
            await context.bot.send_photo(
                chat_id=ADMIN_ID,
                photo=order["receipt_file_id"],
                caption=caption,
                reply_markup=kb,
            )
        return
    except Exception as exc:
        log.error("مش قادر أبعت الإيصال للأدمن: %s", exc)
    # لو الإيصال مش عارف يتبعت، بنبعت الطلب كنص على الأقل
    try:
        await context.bot.send_message(chat_id=ADMIN_ID, text=caption, reply_markup=kb)
    except Exception as exc:
        log.error("مش قادر أبعت للأدمن خالص: %s", exc)


# ======================================================================
# 7) مسار العميل
# ======================================================================


async def cmd_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data.pop("pending", None)
    kb = categories_kb()
    if kb is None:
        await update.effective_message.reply_text(
            "المتجر فاضي دلوقتي. جرب تاني بعد شوية."
        )
        return ConversationHandler.END
    await update.effective_message.reply_text(
        "أهلاً بيك في {} 👋\n\nاختار القسم:".format(SHOP_NAME), reply_markup=kb
    )
    return ConversationHandler.END


async def back_to_categories(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    kb = categories_kb()
    if kb is None:
        await query.edit_message_text("المتجر فاضي دلوقتي.")
        return ConversationHandler.END
    await query.edit_message_text("اختار القسم:", reply_markup=kb)
    return ConversationHandler.END


async def show_category(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    try:
        idx = int(query.data.split(":", 1)[1])
    except (IndexError, ValueError):
        return ConversationHandler.END
    cats = category_names()
    kb = products_kb(idx)
    if kb is None or not (0 <= idx < len(cats)):
        await query.edit_message_text("القسم ده فاضي دلوقتي.", reply_markup=categories_kb())
        return ConversationHandler.END
    await query.edit_message_text("منتجات {}:".format(cats[idx]), reply_markup=kb)
    return ConversationHandler.END


async def show_product(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    pid = query.data.split(":", 1)[1]
    p = get_product(pid)
    if p is None:
        await query.edit_message_text("المنتج ده مش موجود خلاص.", reply_markup=categories_kb())
        return ConversationHandler.END
    have = stock_of(p)
    if have <= 0:
        await query.edit_message_text(
            "المنتج ده خلص من المخزون.", reply_markup=categories_kb()
        )
        return ConversationHandler.END
    text = "{}\n\n{}\n\nالسعر: {} {}\nالمتاح: {}\n\nاختار الكمية:".format(
        p.get("name", ""),
        p.get("description", "") or "-",
        money(price_of(p)),
        CURRENCY,
        have,
    )
    await query.edit_message_text(text, reply_markup=qty_kb(pid, have))
    return S_QTY


async def pick_qty(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    parts = query.data.split(":")
    if len(parts) != 3:
        return ConversationHandler.END
    pid = parts[1]
    try:
        qty = int(parts[2])
    except ValueError:
        return ConversationHandler.END
    p = get_product(pid)
    if p is None:
        await query.edit_message_text("المنتج ده مش موجود خلاص.")
        return ConversationHandler.END
    have = stock_of(p)
    if qty < 1 or qty > have:
        await query.edit_message_text(
            "الكمية دي مش متاحة. المتاح {} بس.".format(have),
            reply_markup=qty_kb(pid, have),
        )
        return S_QTY
    context.user_data["pending"] = {"product_id": str(p.get("id")), "qty": qty}
    total = price_of(p) * qty
    kb = InlineKeyboardMarkup(
        [
            [InlineKeyboardButton("تأكيد الطلب", callback_data="ok:{}:{}".format(pid, qty))],
            [InlineKeyboardButton("رجوع", callback_data="back:cats")],
        ]
    )
    await query.edit_message_text(
        "طلبك:\n\n"
        "{} × {}\n"
        "سعر الوحدة: {} {}\n"
        "الإجمالي: {} {}".format(
            p.get("name", ""),
            qty,
            money(price_of(p)),
            CURRENCY,
            money(total),
            CURRENCY,
        ),
        reply_markup=kb,
    )
    return S_CONFIRM


async def confirm_order(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    parts = query.data.split(":")
    if len(parts) != 3:
        return ConversationHandler.END
    pid = parts[1]
    try:
        qty = int(parts[2])
    except ValueError:
        return ConversationHandler.END
    p = get_product(pid)
    if p is None:
        await query.edit_message_text("المنتج ده مش موجود خلاص.")
        return ConversationHandler.END
    if qty < 1 or qty > stock_of(p):
        await query.edit_message_text("الكمية بقت مش متاحة. ابدأ من الأول /start")
        return ConversationHandler.END
    context.user_data["pending"] = {"product_id": str(p.get("id")), "qty": qty}
    total = price_of(p) * qty
    await query.edit_message_text(
        "تمام. الإجمالي {} {}.\n\n"
        "الدفع:\n{}\n\n"
        "حوّل المبلغ على الرقم اللي فوق، وبعد كده ابعت صورة الإيصال هنا 👇".format(
            money(total), CURRENCY, PAYMENT_INFO
        )
    )
    return S_RECEIPT


async def receipt_hint(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.effective_message.reply_text(
        "مستني صورة الإيصال. ابعت الصورة هنا، أو اكتب /cancel لو عايز تلغي."
    )
    return S_RECEIPT


async def got_receipt(update: Update, context: ContextTypes.DEFAULT_TYPE):
    pending = context.user_data.get("pending")
    if not pending:
        await update.effective_message.reply_text("مفيش طلب مفتوح. ابدأ من /start")
        return ConversationHandler.END

    p = get_product(pending["product_id"])
    if p is None:
        context.user_data.pop("pending", None)
        await update.effective_message.reply_text(
            "المنتج ده بقى مش موجود. ابدأ من /start"
        )
        return ConversationHandler.END

    qty = int(pending["qty"])
    if qty > stock_of(p):
        context.user_data.pop("pending", None)
        await update.effective_message.reply_text(
            "المخزون اتغير والكمية دي بقت مش متاحة. ابدأ من /start"
        )
        return ConversationHandler.END

    message = update.effective_message
    if message.photo:
        file_id = message.photo[-1].file_id
        kind = "photo"
    elif message.document is not None:
        file_id = message.document.file_id
        kind = "document"
    else:
        await message.reply_text("ابعت صورة الإيصال.")
        return S_RECEIPT

    user = update.effective_user
    order_id = create_order(user, p, qty, file_id, kind)
    context.user_data.pop("pending", None)

    await message.reply_text(
        "وصل الإيصال ✅\n"
        "طلبك رقم #{} محفوظ ومستني تأكيد المتجر. هبعتلك رسالة أول ما يتأكد.".format(order_id)
    )

    order = get_order(order_id)
    if order is not None:
        await send_order_to_admin(context, order)
    return ConversationHandler.END


async def cancel_order_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data.pop("pending", None)
    kb = categories_kb()
    await update.effective_message.reply_text(
        "تمام، لغينا الطلب.", reply_markup=kb
    )
    return ConversationHandler.END


# ======================================================================
# 8) مسار الأدمن
# ======================================================================


async def cmd_orders(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_admin(update.effective_user):
        await update.effective_message.reply_text("الأمر ده للمتجر بس.")
        return
    pending = orders_with_status("pending", limit=20)
    if not pending:
        await update.effective_message.reply_text("مفيش طلبات مستنية.")
        return
    lines = ["الطلبات المستنية ({}):".format(len(pending)), ""]
    rows = []
    for order in pending:
        lines.append(
            "#{} | {} × {} | {} {} | {}".format(
                order["id"],
                order["product_name"],
                order["qty"],
                money(order["total"]),
                CURRENCY,
                order["full_name"] or order["username"] or order["user_id"],
            )
        )
        rows.append(
            [
                InlineKeyboardButton(
                    "موافقة #{}".format(order["id"]),
                    callback_data="adm:a:{}".format(order["id"]),
                ),
                InlineKeyboardButton(
                    "رفض #{}".format(order["id"]),
                    callback_data="adm:r:{}".format(order["id"]),
                ),
            ]
        )
    lines.append("")
    lines.append("الإيصال والصورة بتوع كل طلب موجودين في الرسالة اللي جاتلك وقت الطلب.")
    await update.effective_message.reply_text(
        "\n".join(lines), reply_markup=InlineKeyboardMarkup(rows)
    )


async def cmd_products(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_admin(update.effective_user):
        await update.effective_message.reply_text("الأمر ده للمتجر بس.")
        return
    items = all_products()
    if not items:
        await update.effective_message.reply_text("مفيش منتجات. استخدم /addproduct")
        return
    lines = ["المنتجات:"]
    for p in items:
        lines.append(
            "{} | {} | {} {} | مخزون {}".format(
                p.get("id"),
                p.get("name", ""),
                money(price_of(p)),
                CURRENCY,
                stock_of(p),
            )
        )
    await update.effective_message.reply_text("\n".join(lines))


async def cmd_id(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """أمر يشتغل لأي حد: بيقولك الـ ID الرقمي بتاعك."""
    user = update.effective_user
    text = "الـ ID بتاعك: {}\nاليوزر: @{}".format(user.id, user.username or "-")
    if is_admin(user):
        text += "\n\nانت متسجل كأدمن المتجر في البوت ده ✅"
    else:
        text += (
            "\n\nلو انت صاحب المتجر: خد الرقم ده وحطه في ADMIN_ID "
            "في أول ملف البوت، وبعدين وقف البوت وشغله تاني."
        )
    await update.effective_message.reply_text(text)


async def cmd_help(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = (
        "أوامر المتجر:\n"
        "/orders - الطلبات المستنية\n"
        "/products - كل المنتجات والمخزون\n"
        "/addproduct - إضافة منتج\n"
        "/editproduct - تعديل منتج\n"
        "/delproduct - حذف منتج\n"
        "/id - الـ ID بتاعك\n"
        "/cancel - إلغاء أي خطوة\n\n"
        "أوامر العميل:\n"
        "/start - بداية التسوق"
    )
    await update.effective_message.reply_text(text)


async def admin_decision(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    if not is_admin(update.effective_user):
        await query.answer("مش مسموح.", show_alert=True)
        return
    parts = query.data.split(":")
    if len(parts) != 3:
        await query.answer()
        return
    action, order_id = parts[1], parts[2]
    try:
        order_id = int(order_id)
    except ValueError:
        await query.answer()
        return

    order = get_order(order_id)
    if order is None:
        await query.answer("الطلب مش موجود.", show_alert=True)
        return
    if order["status"] != "pending":
        await query.answer(
            "الطلب ده اتحسم قبل كده: {}".format(
                STATUS_AR.get(order["status"], order["status"])
            ),
            show_alert=True,
        )
        return

    if action == "a":
        if not take_from_stock(order["product_id"], order["qty"]):
            await query.answer()
            await context.bot.send_message(
                chat_id=ADMIN_ID,
                text="مش قادر أوافق على الطلب #{}: المخزون أقل من {}. "
                "زوّد المخزون بـ /editproduct أو ارفض الطلب.".format(
                    order_id, order["qty"]
                ),
            )
            return
        set_status(order_id, "approved")
        await query.answer("تمت الموافقة")
        try:
            await query.edit_message_caption(
                caption=order_caption(order) + "\n\nمقبول ✅",
                reply_markup=None,
            )
        except Exception:
            pass
        try:
            await context.bot.send_message(
                chat_id=order["user_id"],
                text="تم تأكيد طلبك رقم #{} ✅\n\n"
                "{} × {}\n"
                "الإجمالي: {} {}\n\n"
                "هنكلمك بخصوص التسليم. شكراً ليك 🙏".format(
                    order_id,
                    order["product_name"],
                    order["qty"],
                    money(order["total"]),
                    CURRENCY,
                ),
            )
        except Exception as exc:
            log.error("مش قادر أبعت للعميل %s: %s", order["user_id"], exc)
        return

    if action == "r":
        set_status(order_id, "rejected")
        await query.answer("تم الرفض")
        try:
            await query.edit_message_caption(
                caption=order_caption(order) + "\n\nمرفوض ❌",
                reply_markup=None,
            )
        except Exception:
            pass
        try:
            await context.bot.send_message(
                chat_id=order["user_id"],
                text="طلبك رقم #{} ماتقبلش. لو في حاجة غلط في الإيصال أو عندك سؤال، "
                "كلمنا على {}.".format(order_id, SUPPORT_CONTACT),
            )
        except Exception as exc:
            log.error("مش قادر أبعت للعميل %s: %s", order["user_id"], exc)
        return

    await query.answer()


# ---------- إضافة منتج ----------


async def add_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_admin(update.effective_user):
        await update.effective_message.reply_text("الأمر ده للمتجر بس.")
        return ConversationHandler.END
    context.user_data["new_product"] = {}
    await update.effective_message.reply_text(
        "اسم المنتج؟ (اكتب /cancel لو عايز توقف)"
    )
    return A_NAME


async def add_name(update: Update, context: ContextTypes.DEFAULT_TYPE):
    name = update.effective_message.text.strip()
    if not name:
        await update.effective_message.reply_text("اكتب اسم المنتج.")
        return A_NAME
    context.user_data.setdefault("new_product", {})["name"] = name
    cats = category_names()
    hint = "الأقسام الموجودة: {}".format("، ".join(cats)) if cats else "مفيش أقسام لسه."
    await update.effective_message.reply_text(
        "القسم؟ اكتب اسم القسم (لو جديد هيتعمل لوحده).\n" + hint
    )
    return A_CATEGORY


async def add_category(update: Update, context: ContextTypes.DEFAULT_TYPE):
    cat = update.effective_message.text.strip()
    if not cat:
        await update.effective_message.reply_text("اكتب اسم القسم.")
        return A_CATEGORY
    context.user_data.setdefault("new_product", {})["category"] = cat
    await update.effective_message.reply_text("السعر؟ (رقم بس، مثال: 250)")
    return A_PRICE


async def add_price(update: Update, context: ContextTypes.DEFAULT_TYPE):
    raw = update.effective_message.text.strip().replace(",", ".")
    try:
        price = float(raw)
    except ValueError:
        await update.effective_message.reply_text("السعر لازم يكون رقم. مثال: 250")
        return A_PRICE
    if price < 0:
        await update.effective_message.reply_text("السعر مش ممكن يكون بالسالب.")
        return A_PRICE
    context.user_data.setdefault("new_product", {})["price"] = price
    await update.effective_message.reply_text("وصف قصير للمنتج؟ (اكتب - لو مفيش)")
    return A_DESC


async def add_desc(update: Update, context: ContextTypes.DEFAULT_TYPE):
    desc = update.effective_message.text.strip()
    if desc == "-":
        desc = ""
    context.user_data.setdefault("new_product", {})["description"] = desc
    await update.effective_message.reply_text("الكمية المتاحة في المخزون؟ (رقم)")
    return A_STOCK


async def add_stock(update: Update, context: ContextTypes.DEFAULT_TYPE):
    raw = update.effective_message.text.strip()
    try:
        stock = int(raw)
    except ValueError:
        await update.effective_message.reply_text("المخزون لازم يكون رقم صحيح. مثال: 10")
        return A_STOCK
    if stock < 0:
        await update.effective_message.reply_text("المخزون مش ممكن يكون بالسالب.")
        return A_STOCK

    new = context.user_data.get("new_product", {})
    data = load_catalog()
    pid = next_product_id(data)
    data["products"].append(
        {
            "id": pid,
            "category": new.get("category", "منتجات"),
            "name": new.get("name", ""),
            "price": new.get("price", 0),
            "description": new.get("description", ""),
            "stock": stock,
        }
    )
    save_catalog(data)
    context.user_data.pop("new_product", None)
    await update.effective_message.reply_text(
        "تمت إضافة المنتج ✅\n\n"
        "{} ({})\n"
        "السعر: {} {}\n"
        "المخزون: {}".format(
            new.get("name", ""),
            pid,
            money(new.get("price", 0)),
            CURRENCY,
            stock,
        )
    )
    return ConversationHandler.END


# ---------- تعديل منتج ----------


async def edit_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_admin(update.effective_user):
        await update.effective_message.reply_text("الأمر ده للمتجر بس.")
        return ConversationHandler.END
    items = all_products()
    if not items:
        await update.effective_message.reply_text("مفيش منتجات. استخدم /addproduct")
        return ConversationHandler.END
    rows = [
        [
            InlineKeyboardButton(
                "{} - {}".format(p.get("name", ""), p.get("id"))[:60],
                callback_data="ed:{}".format(p.get("id")),
            )
        ]
        for p in items
    ]
    await update.effective_message.reply_text(
        "اختار المنتج اللي عايز تعدله:", reply_markup=InlineKeyboardMarkup(rows)
    )
    return E_PICK


async def edit_pick(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    pid = query.data.split(":", 1)[1]
    p = get_product(pid)
    if p is None:
        await query.edit_message_text("المنتج مش موجود.")
        return ConversationHandler.END
    rows = [
        [
            InlineKeyboardButton("الاسم", callback_data="ef:{}:name".format(pid)),
            InlineKeyboardButton("القسم", callback_data="ef:{}:category".format(pid)),
        ],
        [
            InlineKeyboardButton("السعر", callback_data="ef:{}:price".format(pid)),
            InlineKeyboardButton("المخزون", callback_data="ef:{}:stock".format(pid)),
        ],
        [InlineKeyboardButton("الوصف", callback_data="ef:{}:description".format(pid))],
    ]
    await query.edit_message_text(
        "{} - تعديل إيه؟".format(p.get("name", "")),
        reply_markup=InlineKeyboardMarkup(rows),
    )
    return E_FIELD


FIELD_AR = {
    "name": "الاسم",
    "category": "القسم",
    "price": "السعر",
    "stock": "المخزون",
    "description": "الوصف",
}


async def edit_field(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    parts = query.data.split(":")
    if len(parts) != 3:
        return ConversationHandler.END
    pid, field = parts[1], parts[2]
    if field not in FIELD_AR:
        return ConversationHandler.END
    p = get_product(pid)
    if p is None:
        await query.edit_message_text("المنتج مش موجود.")
        return ConversationHandler.END
    context.user_data["edit"] = {"pid": pid, "field": field}
    current = p.get(field, "")
    await query.edit_message_text(
        "القيمة الحالية لـ {}: {}\n\nابعت القيمة الجديدة:".format(
            FIELD_AR[field], current if current != "" else "-"
        )
    )
    return E_VALUE


async def edit_value(update: Update, context: ContextTypes.DEFAULT_TYPE):
    edit = context.user_data.get("edit")
    if not edit:
        await update.effective_message.reply_text("مفيش تعديل مفتوح. ابدأ بـ /editproduct")
        return ConversationHandler.END
    field = edit["field"]
    raw = update.effective_message.text.strip()
    value = raw

    if field in ("price", "stock"):
        try:
            num = float(raw.replace(",", "."))
        except ValueError:
            await update.effective_message.reply_text("لازم رقم. جرب تاني:")
            return E_VALUE
        if num < 0:
            await update.effective_message.reply_text("مش ممكن يكون بالسالب. جرب تاني:")
            return E_VALUE
        value = num if field == "price" else int(num)
    elif not raw:
        await update.effective_message.reply_text("القيمة مش ممكن تكون فاضية. جرب تاني:")
        return E_VALUE

    data = load_catalog()
    done = False
    for p in data["products"]:
        if str(p.get("id")) == str(edit["pid"]):
            p[field] = value
            done = True
            break
    if not done:
        context.user_data.pop("edit", None)
        await update.effective_message.reply_text("المنتج مش موجود.")
        return ConversationHandler.END
    save_catalog(data)
    context.user_data.pop("edit", None)
    await update.effective_message.reply_text(
        "تم التعديل ✅\n{} بقى: {}".format(FIELD_AR[field], value)
    )
    return ConversationHandler.END


# ---------- حذف منتج ----------


async def del_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_admin(update.effective_user):
        await update.effective_message.reply_text("الأمر ده للمتجر بس.")
        return ConversationHandler.END
    items = all_products()
    if not items:
        await update.effective_message.reply_text("مفيش منتجات.")
        return ConversationHandler.END
    rows = [
        [
            InlineKeyboardButton(
                "{} - {}".format(p.get("name", ""), p.get("id"))[:60],
                callback_data="dl:{}".format(p.get("id")),
            )
        ]
        for p in items
    ]
    await update.effective_message.reply_text(
        "اختار المنتج اللي عايز تحذفه:", reply_markup=InlineKeyboardMarkup(rows)
    )
    return D_PICK


async def del_pick(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    pid = query.data.split(":", 1)[1]
    p = get_product(pid)
    if p is None:
        await query.edit_message_text("المنتج مش موجود.")
        return ConversationHandler.END
    kb = InlineKeyboardMarkup(
        [
            [
                InlineKeyboardButton("احذفه", callback_data="dlc:{}".format(pid)),
                InlineKeyboardButton("لا خلاص", callback_data="dlx"),
            ]
        ]
    )
    await query.edit_message_text(
        "متأكد إنك عايز تحذف \"{}\"؟".format(p.get("name", "")), reply_markup=kb
    )
    return D_CONFIRM


async def del_confirm(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    pid = query.data.split(":", 1)[1]
    data = load_catalog()
    before = len(data["products"])
    data["products"] = [p for p in data["products"] if str(p.get("id")) != str(pid)]
    if len(data["products"]) == before:
        await query.edit_message_text("المنتج مش موجود.")
        return ConversationHandler.END
    save_catalog(data)
    await query.edit_message_text("تم حذف المنتج ✅")
    return ConversationHandler.END


async def del_cancel(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    await query.edit_message_text("تمام، مفيش حذف.")
    return ConversationHandler.END


async def cancel_admin(update: Update, context: ContextTypes.DEFAULT_TYPE):
    context.user_data.pop("new_product", None)
    context.user_data.pop("edit", None)
    await update.effective_message.reply_text("تمام، وقفنا.")
    return ConversationHandler.END


# ======================================================================
# 9) الأخطاء + تشغيل البوت
# ======================================================================


async def on_error(update: object, context: ContextTypes.DEFAULT_TYPE):
    log.error("خطأ: %s", context.error, exc_info=context.error)
    try:
        await context.bot.send_message(
            chat_id=ADMIN_ID, text="حصل خطأ في البوت: {}".format(context.error)
        )
    except Exception:
        pass
    if isinstance(update, Update) and update.effective_chat is not None:
        try:
            await context.bot.send_message(
                chat_id=update.effective_chat.id,
                text="حصلت مشكلة مؤقتة. جرب تاني، ولو كررت كلمنا على {}.".format(
                    SUPPORT_CONTACT
                ),
            )
        except Exception:
            pass


async def post_init(app: Application):
    try:
        from telegram import BotCommand

        await app.bot.set_my_commands(
            [
                BotCommand("start", "بداية التسوق"),
                BotCommand("id", "الـ ID بتاعك"),
                BotCommand("cancel", "إلغاء"),
                BotCommand("help", "مساعدة"),
            ]
        )
    except Exception as exc:
        log.warning("مش قادر أظبط قائمة الأوامر: %s", exc)


def build_app():
    app = Application.builder().token(BOT_TOKEN).post_init(post_init).build()

    shop = ConversationHandler(
        entry_points=[
            CommandHandler("start", cmd_start),
            CallbackQueryHandler(show_category, pattern=r"^cat:\d+$"),
            CallbackQueryHandler(show_product, pattern=r"^prod:"),
            CallbackQueryHandler(back_to_categories, pattern=r"^back:cats$"),
        ],
        states={
            S_QTY: [
                CallbackQueryHandler(pick_qty, pattern=r"^qty:"),
                CallbackQueryHandler(back_to_categories, pattern=r"^back:cats$"),
            ],
            S_CONFIRM: [
                CallbackQueryHandler(confirm_order, pattern=r"^ok:"),
                CallbackQueryHandler(back_to_categories, pattern=r"^back:cats$"),
            ],
            S_RECEIPT: [
                MessageHandler(filters.PHOTO | filters.Document.IMAGE, got_receipt),
                MessageHandler(filters.TEXT & ~filters.COMMAND, receipt_hint),
                CommandHandler("cancel", cancel_order_cmd),
            ],
        },
        fallbacks=[CommandHandler("cancel", cancel_order_cmd)],
        allow_reentry=True,
    )

    admin = ConversationHandler(
        entry_points=[
            CommandHandler("addproduct", add_start),
            CommandHandler("editproduct", edit_start),
            CommandHandler("delproduct", del_start),
        ],
        states={
            A_NAME: [MessageHandler(filters.TEXT & ~filters.COMMAND, add_name)],
            A_CATEGORY: [MessageHandler(filters.TEXT & ~filters.COMMAND, add_category)],
            A_PRICE: [MessageHandler(filters.TEXT & ~filters.COMMAND, add_price)],
            A_DESC: [MessageHandler(filters.TEXT & ~filters.COMMAND, add_desc)],
            A_STOCK: [MessageHandler(filters.TEXT & ~filters.COMMAND, add_stock)],
            E_PICK: [CallbackQueryHandler(edit_pick, pattern=r"^ed:")],
            E_FIELD: [CallbackQueryHandler(edit_field, pattern=r"^ef:")],
            E_VALUE: [MessageHandler(filters.TEXT & ~filters.COMMAND, edit_value)],
            D_PICK: [CallbackQueryHandler(del_pick, pattern=r"^dl:")],
            D_CONFIRM: [
                CallbackQueryHandler(del_confirm, pattern=r"^dlc:"),
                CallbackQueryHandler(del_cancel, pattern=r"^dlx$"),
            ],
        },
        fallbacks=[CommandHandler("cancel", cancel_admin)],
        allow_reentry=True,
    )

    # محادثة الأدمن في جروب -1 عشان تتقدم على أي حاجة تانية
    app.add_handler(admin, group=-1)
    app.add_handler(shop, group=0)
    app.add_handler(CommandHandler("orders", cmd_orders), group=0)
    app.add_handler(CommandHandler("products", cmd_products), group=0)
    app.add_handler(CommandHandler("id", cmd_id), group=0)
    app.add_handler(CommandHandler("help", cmd_help), group=0)
    app.add_handler(CallbackQueryHandler(admin_decision, pattern=r"^adm:"), group=0)
    app.add_error_handler(on_error)
    return app


def main():
    if not BOT_TOKEN or ":" not in BOT_TOKEN or "حط" in BOT_TOKEN:
        print("لازم تحط التوكن بتاع البوت في المتغير BOT_TOKEN فوق.")
        raise SystemExit(1)
    if not ADMIN_ID:
        print("لازم تحط الـ ADMIN_ID بتاعك في الإعدادات فوق.")
        raise SystemExit(1)

    os.makedirs(BASE_DIR, exist_ok=True)
    init_db()
    load_catalog()  # بيعمل products.json لو مش موجود
    log.info("البوت شغال. المتجر: %s", SHOP_NAME)
    app = build_app()
    app.run_polling(allowed_updates=Update.ALL_TYPES)


if __name__ == "__main__":
    main()
