# Android-IA-Local

# Comparativa de models a Ollama (Activitat 1)
 
Prova amb la mateixa pregunta als dos models:
 
> Descriu el protocol HTTP en una frase en català
 
| | **qwen3:14b** | **llama3.2:3b** |
|---|---|---|
| Temps de càrrega | 1,55 ms (ja era a memòria) | 1,40 ms (ja era a memòria) |
| Eval rate | 15,66 tokens/s | 65,05 tokens/s |
| Temps total | 20,1 s (309 tokens, la majoria de "thinking") | 1,1 s (67 tokens) |
| Qualitat en català | Bona | Dolenta |
 
## Opinió sobre la qualitat
 
- **qwen3:14b:** la frase és correcta, natural i compleix la consigna d'una sola frase. Només té detalls menors: deixa "HyperText" sense adaptar i "per la web" sonaria millor com "a la web". El raonament intern el fa en anglès, però la resposta final surt en català.
- **llama3.2:3b:** és molt ràpid, però el català és pobre. Escriu "es" sense accent (hauria de ser "és") i s'inventa paraules com "màrquesis" i "requereses". També diu coses sense sentit, com "comunicació de bits" i "construcció de web". Sembla català barrejat amb castellà.
## Conclusió
 
llama3.2:3b és 4 vegades més ràpid, però no val per a res en català. qwen3:14b és prou ràpid per a l'ús diari i la qualitat és molt millor.
 
## Notes
 
- El temps de càrrega no és comparable, perquè a les dues proves el model ja estava a memòria.
- Els 20 s de qwen3 són en bona part el "thinking". Per desactivar-lo: `ollama run qwen3:14b --think=false` (o `/set nothink` dins la sessió).
- Amb una sola prova la comparació és orientativa.
 
