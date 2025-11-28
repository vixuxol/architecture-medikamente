## Матрица защиты данных (At Rest/ In Transit)

| Данные | Категория | В чем необходимость защиты | Инструменты защиты At Rest | Инструменты защиты In Transit |
| --- | ---- | --- | ---- | ----|
| Персональные данные пациента (ФИО, дата рождения, паспорт, контакты) | PII (критическая) | Риск утечки Персональных данных; соответствие 152-ФЗ; доступ строко по ролям/атрибутам  | KMS/Vault управление ключами; TDE в БД; Bitlocker для файлов;  ABAC/RBAC |  TLS для веб-трафика, mTLS для сервис-сервис, VPN для удаленного доступа, API-Gateway для валидации |
| Медицинские данные |  HEALTH (cверхкритическая)| Спецкатегория персональных данных, врачебная тайна; конфиденциальность и полный аудит доступа | HSM модули для ключей; Object Storage шифрование; Application-level шифрование; Immutable backup | mTLS для всех интеграий; zero-trust сеть; сегментация VLAN;
|Финансовые данные (чеки, платежи, договоры) | FINANCE (высокая)| Предотвращение подмены или мошенничества, соответствие 54-ФЗ; целостность данных | цифровая подпись документов; Hash-based integrity; PCI DSS compliant storage; Hardware Security Modules | TLS с PFS; Secure FTP для ККМ; Certificate pinning
| Журналы/аудит | AUDIT (средняя) | Содержат персональные данные и иногда медицинские данные; доказательность; расследование инцидентов; | WORM storage, Encrypted log files | Syslog over TLS, Logstash с шифрованием, Secure log shipping |
| Метаданные/бэкапы | SYSTEM (средняя) | Утечки скрытых атрибутов; восстановление после инцидентов; RTO/RPO | Backup encryption, Air-gapped copies, Key rotation | Secure replication, Bandwidth throttling, Encrypted backup transfer| 
| ТМЦ/склад | OPERATIONAL (низкая) | Возможна деанонимизация пациента через сопоставление | Database encryption, Data minimization, Access segmentation, Column-level security | VLAN segmentation, Firewall rules,  Network ACLs | 
| Почтовые вложения | PII + HEALTH (высокая) | Неконтролируемое распространение, человеческий фактор, фишинг | DLP content inspection, Encrypted attachments,  S/MIME шифрование, Content disarmament | TLS для SMTP, Encrypted email protocols,  DMARC/DKIM/SPF| 


