# Notification telegrambot with gspread

## 순서
1. gspread로 읽어 온다 (마지막 30 line 만 읽어 온다) --> list_latest
2. list_today = list_latest 중에 today, 세무사 인 것만 가져 온다
3. list_txt = txt file 을 가져와서 읽는다.
4. list_new = list_today - list_txt
5. txt file 에서 list_txt를 지우고, list_today