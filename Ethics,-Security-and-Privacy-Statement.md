> Part B - There must also be an ethics security and privacy statement (limited to **2 pages**) specific to your product.

# Local LLM, RAG and image generation

The LLM, RAG system and image generation server all run locally, with no external communications made while using the project (except oder an encrypted LAN connection in multiplayer). This provides the following benefits:

- No private data is ever shared with third-party software.
- The project is immune to remote cyber-attacks as it never connects to an external network such as Wi-Fi.

# External document usage rights

The RAG system includes a corpus of externally-sourced documents such as research articles. All of these documents are licensed under a [Creative Commons licence](https://creativecommons.org/licenses/). Licensing information can be found in `backend/rag/cleaned_data/metadata/other_metadata.json` and `backend/rag/cleaned_data/metadata/pmc_metadata.json`.

Note that some of these documents are used under a licence that doesn't permit commercial use. If this project is to be commercialised, these documents will need to be removed from the source code and the RAG database will need to be reconstructed so that these documents are excluded.

# Network security in multiplayer

TODO ADD THIS SECTION

# Ethical user testing

See [Week 10 user testing](/manya-k/DECO3801---Data-Busters/wiki/Week-10-user-testing) for information about how ethical standards were upheld during our user testing.

# Collection of user data

The only personal or potentially identifying data collected from the user is their name, used to identify a player in multiplayer. The player is encouraged to use a pseudonym/nickname instead of their real name. This information is permanently deleted after a player's session ends.

# Potentially triggering topics regarding mental conditions

TODO REWRITE SO THAT IT DOESN'T SOUND OFFENSIVE

The RAG corpus includes research papers that mention memory-related conditions (e.g. Alzheimers, PTSD) etc. For any users who might have had personal experience with such conditions, these topics are potentially triggering, and so we advise such users to exercise caution before playing.

We ensured the factual legitimacy of any research papers that mention such topics to ensure we are not mis-representing them.

# Accessibility

TODO ADD ANYTHING ELSE

The game has a text-to-speech feature that reads out the scenarios, questions and options during gameplay to make the project more accessible to users with hearing impairments.