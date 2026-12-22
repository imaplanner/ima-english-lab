# IMA English Lab — Native-Language Pronunciation Support

**Status:** Product specification draft  
**Version:** 0.1  
**Scope:** Learner-friendly written and audio pronunciation support, localized to the learner's strongest or selected language.

## 1. Product objective

For every pronunciation lesson and eligible vocabulary item, provide three coordinated layers:

1. **English audio:** a clear model of the target expression, with replay and optional slower playback.
2. **Written pronunciation aid:** a readable approximation designed for the learner's own language, explaining how to produce the English sounds.
3. **Target English form:** the correct English spelling, with syllable boundaries and stress visually identified where useful.

The written aid is a bridge for beginners, not a replacement for listening, phonetic awareness, or learning English sound patterns.

## 2. Learner language

- Detect the app interface language when available, but do not assume it is the learner's strongest spoken language.
- Allow the learner to confirm or change their explanation/pronunciation-support language in profile settings.
- Use that language consistently for explanations, sound comparisons, and pronunciation guides.
- If the learner's language is unknown, use the selected interface language and allow correction.

## 3. Example lesson presentation

For an English target such as **ABOUT**, a Spanish-speaking learner may see:

- **English:** ABOUT
- **Audio:** native-quality English audio, replayable.
- **Syllable stress:** second syllable highlighted.
- **Spanish-friendly sound guide:** a carefully designed approximation that helps the learner approach the English sounds.
- **Meaning:** depende del contexto; for example, “sobre/acerca de”.
- **Tip:** the first vowel is reduced and unstressed; do not pronounce it as a full Spanish “a”.
- **Practice:** listen, repeat, record, compare, and retry.

The approximation must be written specifically for the learner's language. Avoid pretending English sounds map perfectly to Spanish letters. For example, do not teach that the English schwa is identical to a Spanish vowel.

## 4. Audio requirements

- Provide an English pronunciation model for each target.
- Offer normal and slower playback without changing the intended phonemes or stress pattern.
- Where pedagogically useful, provide careful-speech and connected-speech versions.
- Use more than one English variety when the target has meaningful regional differences; label each variety.
- Do not fabricate audio availability. If a voice/audio model is unavailable, show a clear fallback state.

## 5. Written pronunciation guide requirements

Each guide should:
- Be localized to the learner's confirmed language.
- Mark the stressed syllable clearly.
- Show syllable segmentation only when it helps.
- Explain sounds that do not exist, or do not function the same way, in the learner's language.
- Identify reduced vowels, linking, silent letters, and other relevant patterns.
- Include a short warning when a spelling approximation is inherently imperfect.
- Avoid misleading respellings that train the learner to replace an English phoneme with a different familiar sound.

For advanced learners, allow an optional IPA view. Keep IPA optional and explain it when enabled.

## 6. Practice loop

1. Listen to the English model.
2. Read the learner-language sound guide.
3. Listen again while following the stress/syllable highlighting.
4. Repeat aloud.
5. Record the learner's attempt.
6. Receive targeted feedback on one or two observable features.
7. Repeat in a phrase or short dialogue.

The learner may hide the written guide over time to reduce dependence on it.

## 7. Personalization and progression

- Begin with accessible learner-language approximations where helpful.
- Gradually shift emphasis toward English phonemes, stress, and listening discrimination.
- Reduce or hide the approximation as the learner demonstrates reliable perception and production.
- Track individual pronunciation targets based on observed evidence, not solely on assumptions about the learner's first language.

## 8. Quality and safety

- Have localized guides reviewed by qualified language educators or trained reviewers who understand both the learner language and the target English variety.
- Use audio-aligned phonetic references; do not derive the guide from spelling alone.
- Mark the target accent/variety (for example, General American or contemporary Southern British) when relevant.
- Never claim a respelling guarantees native-like pronunciation.
- Preserve intelligibility and effective communication as the goal; do not erase or stigmatize the learner's accent.

## 9. MVP acceptance criteria

1. The learner can select or confirm their pronunciation-support language.
2. Pronunciation lessons display English spelling, English audio, stress highlighting, and a localized written sound guide.
3. The learner can replay audio and practice by recording.
4. The guide explains important sound differences rather than relying on misleading letter substitutions.
5. IPA is available as an optional advanced view.
6. The learner can gradually hide the guide as proficiency improves.
