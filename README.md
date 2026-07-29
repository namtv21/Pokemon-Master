# PokeMaster

Game nhập vai Pokémon 2D được phát triển độc lập bằng Unity và C#, tập trung vào khám phá thế giới, chiến đấu theo lượt, phát triển đội hình và cốt truyện nhiều scene.

[Gameplay Demo](https://youtu.be/5jgZBk3otcc) | [Portfolio Case Study](https://namtv21-portfolio.pages.dev)

- **Trạng thái:** V1.0.0 Release Candidate
- **Nền tảng:** Windows PC
- **Vai trò:** Solo Developer

## Tổng quan

PokeMaster được xây dựng như một project gameplay và systems programming hoàn chỉnh thay vì một battle prototype riêng lẻ. Người chơi có thể khám phá nhiều khu vực, gặp Pokémon trên bản đồ hoặc qua encounter, chiến đấu, thu phục, phát triển đội hình và tiếp tục nhiệm vụ xuyên nhiều scene.

Quy mô triển khai:

- 22 scene trong Build Settings
- 250 Pokémon data assets
- 573 move data assets
- Wild, trainer, fishing và overworld battle
- Party, inventory, storage, Pokédex và Pokémon House
- Main story, quest, NPC state và save/load nhiều slot

## Gameplay

- Khám phá overworld bằng Tilemap, trigger, cửa và spawn point giữa các scene
- Turn-based battle với chỉ số, type effectiveness, PP, status và skill effect
- Thu phục Pokémon bằng Poké Ball hoặc điều kiện encounter trên overworld
- EXP, level up, học chiêu, tiến hóa nhánh, friendship và bond
- Encounter theo khu vực, hệ và dải level
- Quest và main story với dialog, choice, battle outcome, flag và NPC movement
- Tương tác Pokémon companion dựa trên tính cách, mood và mức độ gắn bó
- AI companion chat có ngữ cảnh theo Pokémon và tiến độ game, kèm phản hồi offline khi backend không khả dụng

## Điểm kỹ thuật

- **Finite State Machine:** `GameController` chỉ chuyển input cho hệ thống phù hợp với trạng thái hiện tại.
- **Data-driven content:** Pokémon, move, item, learnset và evolution được cấu hình bằng `ScriptableObject`.
- **Event-driven flow:** quest nhận gameplay event; dialog và battle trả kết quả để story quyết định bước tiếp theo.
- **Persistent runtime:** `BootstrapLoader` tạo các system dùng chung một lần và duy trì chúng xuyên scene.
- **Versioned save data:** JSON snapshot lưu party, storage, item, badge, quest, story flag, trigger và trạng thái NPC.
- **Scene isolation:** camera, audio listener và input được cô lập khi chuyển giữa overworld, battle và cutscene.
- **Offline-first companion:** personality, mood và phản hồi cơ bản chạy trong game; online chat đi qua một backend proxy tách biệt.

## Công nghệ

- Unity `2022.3.62f2` LTS
- C# và Unity 2D
- Tilemap, Animator, Physics2D, TextMeshPro và SceneManager
- ScriptableObject, Resources và JSON serialization
- Cloudflare Workers/KV cho online companion integration
- Git và GitHub

## Cấu trúc

```text
Assets/
  Game/Resources/       Runtime data và prefab
  Scenes/               Gameplay scenes
  Editor/               Công cụ tạo và cập nhật dữ liệu
  script/
    Battle/             Battle flow, action và UI
    Character/          Player, NPC và movement
    Common/             Bootstrap, dialog, audio và feedback
    Menu/               Party, inventory, Pokédex và House
    Pokemon/            Runtime model, move, item và database
    Story/              Sequence, trigger và story action
    System/             Game state, save/load, quest và storage
CloudflareWorker/       Backend proxy tùy chọn cho companion chat
KVData/                 Dữ liệu companion được xuất để nạp vào KV
```

## Chạy project

1. Cài Unity Hub và Unity `2022.3.62f2`.
2. Clone repository và thêm thư mục project vào Unity Hub.
3. Mở project, chờ Unity import toàn bộ asset.
4. Mở `Assets/Scenes/MainMenuScreen.unity`.
5. Chạy Play Mode.

Hệ thống cung cấp AutoSave và bốn manual save slot. Dữ liệu được ghi qua `Application.persistentDataPath`; save legacy cạnh file thực thi vẫn được hỗ trợ đọc để bảo đảm tương thích ngược.

## Phi thương mại

PokeMaster là project phi thương mại phục vụ học tập và portfolio. Pokémon cùng các tài sản liên quan thuộc quyền sở hữu của các chủ sở hữu tương ứng; repository không đại diện cho một sản phẩm Pokémon chính thức.
