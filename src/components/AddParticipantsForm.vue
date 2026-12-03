<template>
    <Teleport to="body">
        <div v-if="show" class="participants-modal-overlay" @click.self="close">
            <div class="participants-modal" role="dialog" aria-modal="true" :aria-label="title">

                <!-- HEADER -->
                <div class="modal-header">

                    <div class="modal-title">
                        <h2>{{ title }}</h2>

                        <p>
                            Vyberte účastníkov, ktorých chcete pridať do ligy.
                        </p>
                    </div>

                    <button class="modal-close" type="button" aria-label="Zavrieť" @click="close">
                        ✕
                    </button>

                </div>

                <!-- INFO -->
                <div class="selection-info">
                    <span>
                        Dostupní účastníci:
                        <strong>{{ items.length }}</strong>
                    </span>

                </div>

                <!-- EMPTY STATE -->
                <div v-if="!items.length" class="empty-state">
                    Momentálne nie sú dostupní žiadni účastníci.
                </div>

                <!-- PARTICIPANTS -->
                <div v-else class="participants-content">

                    <input v-model="search" type="text" :placeholder="`Začni písať meno...`" autocomplete="off"
                        class="participant-search" />

                    <div v-if="!search.trim()" class="empty-message">
                        Začni písať meno pre vyhľadanie účastníkov.
                    </div>

                    <div v-else-if="!filteredItems.length" class="empty-message">
                        Nenašli sa žiadni účastníci.
                    </div>

                    <ul v-else class="items-grid">
                        <li v-for="item in filteredItems" :key="item.id">

                            <label class="checkbox-card" :class="{ 'is-selected': selected.includes(item.id) }">
                                <input type="checkbox" :value="item.id" v-model="selected" class="visually-hidden" />

                                <span class="checkmark"></span>
                                <span class="item-name">{{ item.name }}</span>
                            </label>

                        </li>
                    </ul>

                </div>

                <!-- VYBRANÍ ÚČASTNÍCI -->
                <div v-if="selectedItems.length" class="selected-participants">

                    <div class="selected-header">
                        <h4>Vybraní účastníci</h4>
                        <span>{{ selected.length }}</span>
                    </div>

                    <div class="selected-list">

                        <div v-for="item in selectedItems" :key="item.id" class="selected-item">
                            <span class="selected-item-name">
                                {{ item.name }}
                            </span>

                            <button type="button" class="remove-selected" @click="removeSelected(item.id)"
                                aria-label="Odstrániť z výberu">
                                ✕
                            </button>
                        </div>

                    </div>

                </div>

                <!-- FOOTER -->
                <div class="modal-footer">

                    <AppButton label="Zavrieť" type="default" htmlType="button" @clicked="close" />

                    <AppButton :label="submitLabel" icon="✅" type="create" htmlType="button"
                        :disabled="selected.length === 0" @clicked="submit" />

                </div>

            </div>
        </div>
    </Teleport>
</template>

<script>
import AppButton from './AppButton.vue';

export default {
    name: 'AddParticipantsForm',

    emits: ['submit', 'close'],

    props: {
        show: {
            type: Boolean,
            required: true
        },

        items: {
            type: Array,
            required: true
        },

        title: {
            type: String,
            required: true
        },

        submitLabel: {
            type: String,
            required: true
        }
    },

    data() {
        return {
            selected: [],
            search: ''
        };
    },

    watch: {
        show(newValue) {
            if (newValue) {
                this.resetForm();

                document.addEventListener(
                    'keydown',
                    this.handleKeydown
                );
            } else {
                document.removeEventListener(
                    'keydown',
                    this.handleKeydown
                );

                this.resetForm();
            }
        }
    },

    beforeUnmount() {
        document.removeEventListener(
            'keydown',
            this.handleKeydown
        );
    },

    computed: {
        filteredItems() {
            const query = this.search.trim().toLowerCase();

            if (!query) {
                return [];
            }

            return this.items.filter(item =>
                item.name?.toLowerCase().includes(query)
            ).slice(0, 10);
        },
        selectedItems() {
            return this.items.filter(item =>
                this.selected.includes(item.id)
            );
        }
    },

    methods: {
        submit() {
            if (!this.selected.length) return;

            this.$emit('submit', [...this.selected]);

            this.resetForm();
        },

        close() {
            this.resetForm();
            this.$emit('close');
        },

        resetForm() {
            this.selected = [];
            this.search = '';
        },

        handleKeydown(event) {
            if (event.key === 'Escape') {
                this.close();
            }
        },
        removeSelected(id) {
            this.selected = this.selected.filter(
                selectedId => selectedId !== id
            );
        }
    },

    components: {
        AppButton
    }
};
</script>

<style scoped>
/* =========================
   MODAL OVERLAY
========================= */

.participants-modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 9999;

    display: flex;
    justify-content: center;
    align-items: center;

    padding: 20px;

    background: rgba(0, 0, 0, 0.82);
    backdrop-filter: blur(5px);

    animation: fadeIn 0.2s ease;
}

/* =========================
   MODAL
========================= */

.participants-modal {
    display: flex;
    flex-direction: column;

    width: 100%;
    max-width: 850px;

    max-height: 90vh;

    padding: 25px;
    overflow-y: auto;

    background: #171717;

    border: 1px solid #333;
    border-radius: 18px;

    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.6);

    animation: modalIn 0.25s ease;
}

/* =========================
   HEADER
========================= */

.modal-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;

    gap: 20px;

    padding-bottom: 18px;

    border-bottom: 1px solid #333;
}

.modal-title {
    min-width: 0;
}

.modal-title h2 {
    margin: 0;

    color: white;
    font-size: 1.5rem;
    font-weight: 700;
}

.modal-title p {
    margin: 7px 0 0;

    color: #999;
    font-size: 0.85rem;
}

.modal-close {
    display: flex;
    align-items: center;
    justify-content: center;

    width: 38px;
    height: 38px;

    flex-shrink: 0;

    background: #292929;
    border: 1px solid #444;
    border-radius: 8px;

    color: white;
    font-size: 18px;

    cursor: pointer;
    transition: all 0.2s ease;
}

.modal-close:hover {
    background: #444;
    border-color: #666;
}

/* =========================
   SELECTION INFO
========================= */

.selection-info {
    display: flex;
    justify-content: space-between;
    align-items: center;

    gap: 10px;

    padding: 15px 0;

    color: #999;
    font-size: 0.85rem;
}

.selection-info strong {
    color: #4caf50;
}

/* =========================
   PARTICIPANTS GRID
========================= */

.items-grid {
    columns: 280px;

    column-gap: 1.2rem;

    list-style: none;

    padding: 5px 2px;
    margin: 0;

    width: 100%;

    overflow-y: auto;
    overflow-x: hidden;

    flex: 1;
    min-height: 100px;
}

.items-grid li {
    break-inside: avoid;
    margin-bottom: 8px;
}

/* =========================
   PARTICIPANT CARD
========================= */

.checkbox-card {
    display: flex;
    align-items: center;

    gap: 10px;

    width: 100%;
    box-sizing: border-box;

    padding: 11px 13px;

    background: #292929;

    border: 2px solid transparent;
    border-radius: 8px;

    cursor: pointer;
    user-select: none;

    transition: all 0.2s ease;
}

.checkbox-card:hover {
    background: #333;
    border-color: #444;
}

.item-name {
    min-width: 0;
    width: 100%;

    color: #e0e0e0;
    font-size: 0.95rem;

    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;

    transition: color 0.2s ease;
}

/* =========================
   CHECKMARK
========================= */

.checkmark {
    display: flex;
    align-items: center;
    justify-content: center;

    width: 17px;
    height: 17px;

    flex-shrink: 0;

    border: 2px solid #666;
    border-radius: 50%;

    transition: all 0.2s ease;
}

/* SELECTED */

.checkbox-card.is-selected {
    background: rgba(76, 175, 80, 0.1);
    border-color: #4caf50;
}

.checkbox-card.is-selected .item-name {
    color: #4caf50;
    font-weight: 600;
}

.checkbox-card.is-selected .checkmark {
    background: #4caf50;
    border-color: #4caf50;
}

.checkbox-card.is-selected .checkmark::after {
    content: "";

    width: 6px;
    height: 6px;

    background: white;
    border-radius: 50%;
}

/* KEYBOARD ACCESSIBILITY */

.checkbox-card:has(input:focus-visible) {
    outline: 2px solid #4caf50;
    outline-offset: 3px;
}


.participant-search {
    width: 100%;
    padding: 12px 15px;
    margin: 15px 0;
    box-sizing: border-box;

    background: #2a2a2a;
    border: 1px solid #444;
    border-radius: 8px;

    color: white;
    font-size: 0.95rem;
    outline: none;

    transition: border-color 0.2s ease;
}

.participant-search:focus {
    border-color: #4caf50;
}

.participant-search::placeholder {
    color: #888;
}

.empty-message {
    color: #999;
    padding: 20px;
    text-align: center;
}

/* =========================
   EMPTY STATE
========================= */

.empty-state {
    display: flex;
    justify-content: center;
    align-items: center;

    min-height: 180px;

    color: #888;
    text-align: center;
}

/* VYBRANÍ ÚČASTNÍCI */

.selected-participants {
    margin-bottom: 15px;
    padding: 14px;

    background: rgba(76, 175, 80, 0.07);
    border: 1px solid rgba(76, 175, 80, 0.3);
    border-radius: 10px;
}

.selected-header {
    display: flex;
    justify-content: space-between;
    align-items: center;

    margin-bottom: 10px;
}

.selected-header h4 {
    margin: 0;
    color: #4caf50;
    font-size: 0.9rem;
}

.selected-header span {
    color: white;
    background: #2e7d32;
    padding: 3px 9px;
    border-radius: 20px;
    font-size: 0.8rem;
    font-weight: 700;
}

.selected-list {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
}

.selected-item {
    display: flex;
    align-items: center;
    gap: 8px;

    padding: 7px 10px;

    background: #292929;
    border: 1px solid #444;
    border-radius: 7px;
}

.selected-item-name {
    color: #eee;
    font-size: 0.85rem;
}

.remove-selected {
    border: none;
    background: transparent;
    color: #f87171;
    cursor: pointer;
    font-size: 13px;
    padding: 0;
}

.remove-selected:hover {
    color: #ff4444;
}

/* =========================
   FOOTER
========================= */

.modal-footer {
    display: flex;
    justify-content: flex-end;
    align-items: center;

    gap: 10px;

    padding-top: 18px;
    margin-top: 12px;

    border-top: 1px solid #333;
}

/* =========================
   ANIMATIONS
========================= */

@keyframes fadeIn {
    from {
        opacity: 0;
    }

    to {
        opacity: 1;
    }
}

@keyframes modalIn {
    from {
        opacity: 0;
        transform: translateY(15px) scale(0.98);
    }

    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

/* =========================
   MOBILE
========================= */

@media (max-width: 600px) {

    .participants-modal-overlay {
        padding: 0;
    }

    .participants-modal {
        width: 100%;
        height: 100%;
        max-height: 100%;

        padding: 18px 14px;

        border: none;
        border-radius: 0;
    }

    .modal-title h2 {
        font-size: 1.2rem;
    }

    .items-grid {
        columns: 180px;
        column-gap: 8px;
    }

    .checkbox-card {
        padding: 9px;
        gap: 7px;
    }

    .item-name {
        font-size: 0.85rem;
    }

    .modal-footer {
        padding-bottom: 10px;
    }
}
</style>
