<a id="alba-index"></a>

<p align="center">✧　 ·　 ˚　　☾　　⋆　　📍　　⋆　　☽　　˚　 ·　 ✧</p>

<p align="center"><sub>ALBA　 /　 🎬  ЗА КУЛИСАМИ　 /　 ТОМ 19</sub></p>

<h1 align="center">PSN · координаты сцены</h1>

<p align="center"><i>Передача пространственных данных в реальном времени</i></p>

> 💌 **На полях**  
> Я бы отметила на сцене одну точку цветной лентой. Из неё удобнее всего проверять, где у двух программ совпадает начало координат.

### 🎀 Куда заглянуть

| Лист | Закладка | Что здесь искать |
| :---: | :--- | :--- |
| 01 | **[An Open Protocol for On-Stage, Live 3D Position Data](#an-open-protocol-for-on-stage-live-3d-position-data)** | Описание протокола |
| 02 | **[C++ Implementation](#c-implementation)** | Реализация |
| 03 | **[Файлы](#psn-notes)** | Документы и лицензия |

<details>
<summary><b>💡 Набросок проверки</b></summary>

1. Запиши единицы измерения и начало координат.
2. Сравни положение одной неподвижной точки.
3. На тестовой сцене измени одну координату и проверь направление.

</details>

📎 **Оригинал**　[↗ vyv/psn-cpp](https://github.com/vyv/psn-cpp)　 ·　 Ниже сохранено руководство авторов.[^alba-notes]

---

<a id="alba-original"></a>

![psn logo](https://github.com/vyv-ca/psn-cpp/blob/master/doc/psn-logo.png)

# An Open Protocol for On-Stage, Live 3D Position Data

Initially developed as a means for [**VYV**](https://www.vyv.ca)'s [**Photon**](https://www.vyv.ca/products/photon/) Media Server to internally communicate the position of freely-moving projection surfaces, [**PosiStageNet**](https://www.posistage.net/) became an open standard through a close collaboration between [**VYV**](https://www.vyv.ca) and [**MA Lighting**](https://www.malighting.com/), makers of the world-reknowned [**GrandMA2**](https://www.malighting.com/grandma2/) lighting console.

The result is a combined positioning and lighting system that allows for effects of an unparalleled scale, where large numbers of moving lights can precisely follow multiple performers on stage. The protocol’s applications do not stop at lighting – sound designers can use its data to accurately pan sound effects and music automatically according to the action on stage, and automation operators can obtain another level of feedback on the position of motor-driven stage elements – or even set targets. And that’s just the start; the applications of 3D stage positioning systems are only beginning to be explored.

If you have implemented [**PosiStageNet**](https://www.posistage.net/) in your system and would like to be mentioned on the website, or you have used [**PosiStageNet**](https://www.posistage.net/) for a project and would like to submit material for our Projects Showcase, or for other enquiries, please contact us at **info@posistage.net**

# C++ Implementation

This package contains the documentation and a C++ implementation of the protocol. It also contains three simple examples of how to use the implementation from the server or the client side.

The implementation only uses ".hpp" files. If you want to use this implementation in your project, you need to include the file "psn_lib.hpp" in one of your ".cpp" file.  

The implementation is cross-platform so it should compile under Windows, Linux and Mac OS X. In revenge, the example projects will only work under a Windows operating system as they use a Windows specific implementation of a simple udp_socket class. If you want to run these demo on another platform, you will need to write your own udp_socket class.

For any question about the protocol, please write at **info@posistage.net**

<a id="psn-notes"></a>

## 📁 Файлы проекта

[Описание](./doc/) · [Заголовки](./include/) · [Примеры](./examples/vs2015/) · [Лицензия](./LICENSE.md)


---

<p align="center">✧　 ·　 ˚　　☾　　⋆　　📍　　⋆　　☽　　˚　 ·　 ✧</p>

<p align="center"><sub>АЛЬБА　 ·　 PSN · координаты сцены　 ·　 КОНЕЦ ЗАПИСИ</sub></p>

[📖 Оглавление](#alba-index)　 ·　 [↑ Начало руководства](#alba-original)　 ·　 [↗ vyv/psn-cpp](https://github.com/vyv/psn-cpp)

[^alba-notes]: Русская страница с закладками подготовлена для этого форка. Код, лицензия и условия использования остаются у исходного проекта. Идея на полях — предложение для пробы.
