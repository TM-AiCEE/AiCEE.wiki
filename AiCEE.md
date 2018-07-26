### **TODO**

- [ ] 紀錄每次對弈後資料
    - [ ] 每場對弈後
      - [ ] 籌碼的變化
      - [ ] 對手的策略
      - [ ] 勝率多少

- [ ] command line
  - [ ] 暫停機器人
  - [ ] 重啟機器人


- [ ] 重連機制
- [ ] state for coding

- [ ] 某些順子或同花勝率低的牌會因為勝率低而放棄
- [ ] 如果自己是 Big Blind 應該要看評估籌碼風險 盡量跟進
- [ ] 對於每個 stage 應該要有不同的策略
- [ ] 對於籌碼的評估, 應該對於風險 贏多輸少
- [ ] 範例程式碼研究
- [ ] machine learning 的研究
- [ ] 更多的對弈資料
- [ ] 視覺化資料
  - [ ] 在某局對弈中, chips 的變化程度
- [ ] 調整 log 的檔案名稱

### **Deal (pre-flop)**

1. 計算手牌強度 (cards, number of players in the table)

2. 查詢表格: http://www.natesholdem.com/pre-flop-odds.php

3. 例外規則: 

   - Pair: win rate *= 2.0

4. thresholds

   ```
   {"check": 0.15, "call": 0.15, "allin": 0.98, "bet": 0.6, "raise": 0.8, "chipsguard": 0.7}
   ```

### Flop (flop)

使用 

模擬 10000 次, 取得勝率和目前牌面勝率



### 例外規則

- 籌碼保護

  ```python
          chips = 0
          if is_bet_event:
              if win_prob > thresholds["bet"]:
                  if chips <= self.chips * thresholds["chipsguard"]:
                      self._take_action("__bet", Player.Actions.BET, chips)
                  else:
                      self._take_action("__action", Player.Actions.CHECK)
          else:
              act = self._decide_action(win_prob, thresholds)
  ```

  ​

- some players all-in rules

  ```
              # some player all-in rules
              if table.has_allin():
                  logging.info("[do_actions] use all-in rules")
                  if win_prob >= 0.90:
                      act = Player.Actions.ALLIN
  ```

  ```
  logging.info("[do_actions] AiCEE's actions is (%s), amount (%d)",
                           super(Bot, self).ACTIONS_CLASS_TO_STRING[act.value], chips)
  ```


```
File "C:\workspace\AiCEE\plugins\treys\evaluator.py", line 130, in get_five_card_rank_percentage
    return float(hand_rank) / float(LookupTable.MAX_HIGH_CARD)
TypeError: float() argument must be a string or a number, not 'NoneType'
```

