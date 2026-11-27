# Taksi Sifarişlərinin Təhlili | Power BI

Bu layihədə taksi sifarişləri, sürücülər, ödənişlər və yanacaq xərcləri haqqında məlumatlar əsasında interaktiv Power BI hesabatı hazırlanıb. Hesabat rayonlar üzrə fəaliyyət göstəricilərini müqayisə etməyə, sifariş kanallarını və sürücülərin maliyyə göstəricilərini araşdırmağa imkan verir.

## Hesabatın Görünüşü

<img width="1218" height="692" alt="report" src="https://github.com/user-attachments/assets/351d04f3-6665-4cec-8ee7-f9210f8e6861" />
<img width="1212" height="687" alt="reportfiltered" src="https://github.com/user-attachments/assets/41d3e36a-56b4-445f-b1b6-cf2ed84f5b23" />


## Layihənin Məqsədi

Taksi xidmətinin əsas fəaliyyət və maliyyə göstəricilərini bir paneldə toplamaq, sifarişlərin tamamlanmasını izləmək, ödənişləri və yanacaq xərclərini müqayisə etmək.

## Hesabatın Məzmunu

- Ümumi mənfəəti və tamamlanmış sifariş sayını göstərən kartlar.
- Orta gözləmə müddətini dəqiqə ilə və orta səfər məsafəsini kilometrlə göstərən kartlar.
- Rayonlar və rayon müdirləri üzrə sifariş sayını, tamamlanma faizini, orta ödənişi, ümumi ödənişləri, yanacaq xərclərini və mənfəəti müqayisə edən cədvəl.
- Sürücülər üzrə ödəniş məbləğlərini və yanacaq xərclərini müqayisə edən çubuq diaqramı.
- Sifariş kanalları üzrə sifarişlərin statuslara görə bölgüsünü göstərən sütun diaqramı.
- Avtomobil sinfi üzrə seçim etməyə imkan verən filtr.

## Məlumatların Strukturu

Hesabatda aşağıdakı məlumat cədvəllərindən istifadə olunub:

- **Sifarişlər** — sifariş kanalı, status, ödəniş məbləği, yanacaq xərci, gözləmə müddəti, məsafə və avtomobil sinfi.
- **Sürücü** — sürücülər haqqında məlumatlar.
- **Rayon** — rayonlar və rayon müdirləri haqqında məlumatlar.

## İstifadə Olunan Alətlər və Bacarıqlar

- Microsoft Power BI Desktop
- DAX ölçüləri
- Məlumatların vizuallaşdırılması
- İnteraktiv filtrləmə
- Sifariş və xidmət göstəricilərinin təhlili
- Ödəniş, xərc və mənfəət göstəricilərinin müqayisəsi

## Layihə Faylları

- `TaksiReport.pbix` — Power BI hesabatı və məlumat modeli.
- `Taksi_source_1500` — source data

## Hesabatı Necə Açmaq Olar?

1. Bu repozitoriyadan `TaksiReport.pbix` faylını yükləyin.
2. Faylı Microsoft Power BI Desktop proqramında açın.
3. Avtomobil sinfi filtrindən araşdırmaq istədiyiniz sinfi seçin.
4. Qrafiklərdəki elementlərə klikləyərək əlaqəli göstəriciləri müqayisə edin.

GitHub-da hesabatın ekran görüntüsünə baxmaq mümkündür. İnteraktiv imkanlardan istifadə etmək üçün `.pbix` faylını Power BI Desktop proqramında açın.
