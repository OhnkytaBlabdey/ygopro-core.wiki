根据源码和ygocore的本身的解释，对一部分的接口的个人理解如下，有不正确之处还请指出

- set_script_reader

  接口

- set_card_reader

  接口

- set_message_handler

  接口

- create_duel 

  如名字所示

- start_duel

  如名字所示

  duel options

  duel rule

  双方抽卡

  *双人模式处理*

  *add process*

- end_duel

  如名字所示

- set_player_info(`pduel`, `playerid`, `lp`, `start count`, `draw count`)

- get_log_message

- get_message(`pduel`, `buf`)

  向指定缓冲区写入message

  返回长度

- process

- new_card

- new_tag_card

- query_card(`pduel`, `playerid`, `location`,  `sequence`,  `query_flag`, `buf`, `use_cache`)

  - 在场上或存在于其他位置的合法序号上

    ```c++
    pcard->get_infos(buf, query_flag, use_cache)
    ```

    32位对齐

    query_flag从0x01~0x800000依次表示需要以下查询结果

    **code 0x1**

    **position 0x2**

    (上面无法使用缓存)

    alias 0x4

    type 0x8

    level 0x10

    rank 0x20

    attribute 0x20

    race 0x80

    attack 0x10

    defense 0x200

    base_attack 0x400

    base_defense 0x800

    reason 0x1000

    缓存似乎没有意义，功能已经没了

    (以下无法使用缓存)

    ```
    get_info_location()
    c + (l << 8) + (s << 16) + (ss << 24)
    ```

    **reason_card 0x2000**

    **equip_card 0x4000**

    **target_card 0x8000**

    以上几个是卡片位置

    **overlay_card 0x10000**

    大小

    每个32位整数表示卡号

    **counters 0x20000**

    4字节 大小

    每个32位，低位2字节是一个无符号整数（键），高2字节是第二个类型（值）的第一个和第二个元素的和。

    意义不明

    **owner 0x40000**

    32位

    **status 0x80000**

    32位

    (可以用缓存)

    L scale 0x200000

    R scale 0x400000

    link 0x800000

    **32位缓冲区的第一个元素是长度，单位字节**

    **第二个元素是实际执行成功的query_flag**

  - 不存在

    `buf` : `0x04 00 00 00`

    返回4，缓冲区写一个32位的4

    ~~含义是长度只有4~~

- query_field_count

  位置一定是具体的位置

- query_field_card(`pduel`, `playerid`, `location`, `query_flag`, `buf`, `use_cache`)

  对指定location的每一个格子，进行上述`get_infos`，结果依次写入缓冲区。

  如果location在场上，sequence格子没有卡，写一个4字节长度的4。

  如果location不在场上，则跳过没有卡的地方。

  返回值是长度之和

- query_field_info

  按字节对齐

  第一个是常数MSG RELOAD FIELD

  第二个是规则

  ```
  对每个玩家
  	32位 生命值
  	对M区
  		如果有卡
  			写入1
  			写入position
  			写入素材数
  		否则
  			写入0
  	对S区
  		如果有卡
  			写入1
  			写入position
  		否则
  			写入0
  	主卡组数量
  	手卡数量
  	墓地数量
  	除外区数量
  	额外卡组数量
  	额外灵摆数量（？）
  ```

  当前连锁数量

  对每个连锁项

  handler的卡号 4字节

  handler的位置 *上述压缩过的`get_info_location`* 4字节

  控制者 1字节

  诱发location 1字节

  诱发sequence 1字节

  description 4字节

  返回长度

- set_response I

  写入一个32位整数

- set_response B

  写入一个字节序列

- preload_script

  如名字所示