# How this entry was checked

## Compile

```bash
python3 -m py_compile main.py
```

Finishes silently, with no errors.

## Run twice, compare bytes

```bash
rm -rf /tmp/out-cat-1 /tmp/out-cat-2
PYTHONDONTWRITEBYTECODE=1 MAKEFUN_OUTPUT_DIR=/tmp/out-cat-1 python3 main.py
PYTHONDONTWRITEBYTECODE=1 MAKEFUN_OUTPUT_DIR=/tmp/out-cat-2 python3 main.py
cmp /tmp/out-cat-1/entry.txt /tmp/out-cat-2/entry.txt
```

Both runs printed `wrote /tmp/out-cat-N/entry.txt (140 characters)`.
`cmp` stays quiet: the two outputs are byte-identical. `main.py`
writes a fixed string only — no clock, no random numbers, no
downloads — so the same source always yields the same text. After
writing, `main.py` reads the file back, compares it with the entry
byte for byte, and re-checks the gate (one line, 1–200 characters,
no leading or trailing whitespace) on the stored text, failing
loudly if anything differs.

## Gate

```bash
python3 -c "t=open('/tmp/out-cat-1/entry.txt',encoding='utf-8').read(); print(len(t), repr(t))"
wc -c /tmp/out-cat-1/entry.txt
```

Output: `140 'Miso, a one-eyed orange tabby, headbutts the front door at 4 a.m. sharp every morning, then sleeps on my laptop like the rent was never due.'`, 140 bytes. One line, 140 characters, inside the 1–200 character gate, valid UTF-8, not only white space.
