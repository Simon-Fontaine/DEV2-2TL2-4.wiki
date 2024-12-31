# Schéma UML – Colonie de Fourmis

### Description Générale
Ce schéma UML décrit les différentes **classes** faisant partie de ce projet et les **relations** qu’elles entretiennent entre elles.

1. **Colonie**  
   - Il s’agit de la **classe principale**.  
   - Elle **possède** ou **contient** toutes les autres classes (Nourriture, Fourmi, Oeuf et Reine).  
   - Elle gère également la logique globale du projet (mise à jour, pondre œufs, etc.).

2. **Nourriture**  
   - Contient les informations relatives à la **quantité** de nourriture.  
   - Peut être mise à jour au fil du temps (méthode `retirer_quantite`).

3. **Fourmi**  
   - Regroupe les informations sur l’**état** de chaque fourmi (vivante/morte, âge, etc.).  
   - Peut **grandir**, **manger**, et **mourir**.  
   - La **classe Reine hérite** (héritage) de la classe Fourmi.

4. **Reine**  
   - Classe spécialisée de **Fourmi** (héritage).  
   - Permet la **ponte** des œufs.  
   - Fait partie de la `Colonie` et n’existe pas en dehors d’elle.

5. **Oeuf**  
   - Indique la présence de potentiels futurs fourmis (œufs en cours d’incubation).  
   - Peut **éclore** et ainsi **devenir** une `Fourmi`.

---

### Relations Clés

1. **Colonie –> Fourmi / Oeuf / Reine / Nourriture**  
   - Relation de **possession**.  
   - Les instances de ces classes sont gérées par la `Colonie`.

2. **Reine –|> Fourmi**  
   - Relation d’**héritage** ou de **spécialisation** : la `Reine` est une `Fourmi` particulière.

3. **Oeuf –> Fourmi**  
   - Relation de **transition** (l’œuf éclot pour devenir une fourmi).

---

## Diagramme UML (Mermaid)

[![](https://mermaid.ink/img/pako:eNqVVUtu2zAQvYpAIIDdWoJsyZ9qkU2L7poC6a5VITDW2GZrkS5JGUlT3yc-hy_WoUwplC0niDYiOW_mzY_DRzIXOZCEzNdUqU-MLiUtUp5yD7_qzPso1oIz8B6Ph-bzvYUoZcGUl3ifq9WPn65UQLkwsq_4b0skMA4ouTV_V8DRjGS6lEZ602xcyC88RSHjusOTjAOoWvosf-_9KSnXTENmgb3-qY1zTFYIqaETWoDWEjKaGW9aNreC5ZeRVUo6cRvBc8RdBrQMnSB27Vo9J65driZAxplmdA1dmZKgmQSZ1eBevTiCXyQ2lW5T0iWcFwuUzmC-FqZSd0KsT2Um743I9Q3bkufsleiPrdh2w1jdsi0GAh2cnU7iYVbQ-64Udbthy0T5EmTvQiMPvAVlRVcmrTYiX4uvujRnWXZ9de9TcSdBZfVVPAvlhbZraK-uvGG_GQB-neAEaZfysF9SzYSF1qCUDFPiCd_HVRgE73DTaKU4bLChAF0hDsXIpaga6Y0EVueC-cg1f2vnj2vf6w2DYNi_TGNWtWJKNkKpw1MOLZLYJblxW-DNTC3tlORMIWObbdw_xuxURGNnKnYkKXk1gb0ctiYbdkRa2krxyOT713bllMgqtfgmfRu_Q6g2h_0cRwlTNrTVYY9uY0NaIqvh_7t2zZ-oGRoyIAXIgrIc36Gqu1OiV1BgzJVDVP42sB3iaKnFtwc-J4mWJQyIFOVyRZIFXSvclZucarCPWHMKOdNCfrHPnPkNyIby70IUtRnckuSR3JNkFI-C6SgeT6Pxh3gWRbMBeSBJPAnCeBKF0SyOUTKdjncD8rcyEAYzRE9Gk2kYxuEwCie7_5bbN-Y?type=png)](https://mermaid.live/edit#pako:eNqVVUtu2zAQvYpAIIDdWoJsyZ9qkU2L7poC6a5VITDW2GZrkS5JGUlT3yc-hy_WoUwplC0niDYiOW_mzY_DRzIXOZCEzNdUqU-MLiUtUp5yD7_qzPso1oIz8B6Ph-bzvYUoZcGUl3ifq9WPn65UQLkwsq_4b0skMA4ouTV_V8DRjGS6lEZ602xcyC88RSHjusOTjAOoWvosf-_9KSnXTENmgb3-qY1zTFYIqaETWoDWEjKaGW9aNreC5ZeRVUo6cRvBc8RdBrQMnSB27Vo9J65driZAxplmdA1dmZKgmQSZ1eBevTiCXyQ2lW5T0iWcFwuUzmC-FqZSd0KsT2Um743I9Q3bkufsleiPrdh2w1jdsi0GAh2cnU7iYVbQ-64Udbthy0T5EmTvQiMPvAVlRVcmrTYiX4uvujRnWXZ9de9TcSdBZfVVPAvlhbZraK-uvGG_GQB-neAEaZfysF9SzYSF1qCUDFPiCd_HVRgE73DTaKU4bLChAF0hDsXIpaga6Y0EVueC-cg1f2vnj2vf6w2DYNi_TGNWtWJKNkKpw1MOLZLYJblxW-DNTC3tlORMIWObbdw_xuxURGNnKnYkKXk1gb0ctiYbdkRa2krxyOT713bllMgqtfgmfRu_Q6g2h_0cRwlTNrTVYY9uY0NaIqvh_7t2zZ-oGRoyIAXIgrIc36Gqu1OiV1BgzJVDVP42sB3iaKnFtwc-J4mWJQyIFOVyRZIFXSvclZucarCPWHMKOdNCfrHPnPkNyIby70IUtRnckuSR3JNkFI-C6SgeT6Pxh3gWRbMBeSBJPAnCeBKF0SyOUTKdjncD8rcyEAYzRE9Gk2kYxuEwCie7_5bbN-Y)
