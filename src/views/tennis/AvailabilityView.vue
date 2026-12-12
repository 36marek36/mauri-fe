<template>
    <div class="league-detail-container">

        <div v-if="loading" class="loading-state">
            Načítavam dostupné termíny...
        </div>

        <main v-else class="main-layout">
            <div class="left-side">
            </div>

            <div class="right-side">

                <div class="list-or-nothing">

                    <div class="availability-switch">

                        <AppButton v-if="isLoggedIn" label="+" type="create" class="add-availability-btn"
                            @clicked="openCreateModal" />

                        <div class="switch-buttons">
                            <AppButton label="Dvojhra" type="default"
                                :class="{ active: selectedMatchType === 'SINGLES' }"
                                @clicked="changeMatchType('SINGLES')" />

                            <AppButton label="Štvorhra" type="default"
                                :class="{ active: selectedMatchType === 'DOUBLES' }"
                                @clicked="changeMatchType('DOUBLES')" />
                        </div>

                        <span class="availability-heading">
                            VOĽNÉ TERMÍNY
                        </span>

                    </div>

                    <div v-if="filteredAvailability.length === 0" class="empty-state">
                        <div class="empty-icon">📅</div>
                        <div class="empty-title">
                            Žiadne voľné termíny
                        </div>
                        <div class="empty-description">
                            Momentálne nie sú dostupné žiadne termíny
                            pre tento typ zápasu.
                        </div>
                    </div>

                    <table v-else class="availability-table">
                        <colgroup>
                            <col class="col-date">
                            <col class="col-player">
                            <col class="col-time">
                        </colgroup>

                        <tbody>
                            <tr v-for="availability in filteredAvailability" :key="availability.id" class="main-row"
                                @click="selectAvailability(availability)">
                                <!-- Dátum -->
                                <td class="date-info">
                                    <div class="date-day">
                                        {{ formatDay(availability.availableDate) }}
                                    </div>

                                    <div class="date-month">
                                        {{ formatMonth(availability.availableDate) }}
                                    </div>
                                </td>

                                <!-- Hráč -->
                                <td class="player-info">
                                    <div class="participant-name">
                                        {{ availability.ownerName }}
                                    </div>
                                </td>

                                <!-- Čas -->
                                <td class="time-info">
                                    <div class="time-value">
                                        {{ formatTime(availability.startTime) }}
                                        <span class="time-separator">–</span>
                                        {{ formatTime(availability.endTime) }}
                                    </div>
                                </td>
                            </tr>
                        </tbody>
                    </table>

                    <Teleport to="body">
                        <div v-if="showCreateModal" class="modal-overlay" @click.self="showCreateModal = false">

                            <div class="availability-modal">

                                <div class="modal-header">
                                    <h3>Nový voľný termín</h3>

                                    <button class="modal-close" @click="showCreateModal = false">
                                        ×
                                    </button>
                                </div>

                                <div class="modal-body">

                                    <label>Typ zápasu</label>

                                    <select v-model="newAvailability.matchType" @change="onMatchTypeChange">

                                        <option value="SINGLES">Dvojhra</option>
                                        <option value="DOUBLES">Štvorhra</option>

                                    </select>

                                    <!-- Výber tímu iba pri štvorhre -->
                                    <template v-if="newAvailability.matchType === 'DOUBLES'">

                                        <label>Tím</label>

                                        <select v-model="newAvailability.ownerId">

                                            <option value="" disabled>
                                                Vyber tím
                                            </option>

                                            <option v-for="team in teams" :key="team.id" :value="team.id">
                                                {{ team.name }}
                                            </option>

                                        </select>

                                        <div v-if="teamsLoading" class="no-teams">
                                            Načítavam tímy...
                                        </div>

                                        <div v-else-if="teams.length === 0" class="no-teams">
                                            Nemáš vytvorený žiadny tím.
                                        </div>

                                    </template>

                                    <label>Dátum</label>

                                    <input type="date" v-model="newAvailability.availableDate" :min="today" />

                                    <label>Od</label>

                                    <input type="time" v-model="newAvailability.startTime" />

                                    <label>Do</label>

                                    <input type="time" v-model="newAvailability.endTime" />

                                </div>

                                <div class="modal-footer">
                                    <button class="cancel-btn" @click="showCreateModal = false">
                                        Zrušiť
                                    </button>

                                    <button class="save-btn" @click="createAvailability">
                                        Vytvoriť termín
                                    </button>
                                </div>

                            </div>
                        </div>
                    </Teleport>



                </div>
            </div>
        </main>
    </div>
</template>

<script>

import api from '@/axios-interceptor';
import AppButton from '@/components/AppButton.vue';
import { useHeaderStore } from '@/stores/header';
import { useUserStore } from '@/stores/user';

export default {
    data() {
        return {
            loading: false,
            availabilityList: [],
            selectedMatchType: 'SINGLES',
            showCreateModal: false,

            teams: [],
            teamsLoading: false,

            newAvailability: {
                matchType: 'SINGLES',
                ownerId: '',
                availableDate: '',
                startTime: '',
                endTime: ''
            },

            header: useHeaderStore(),
            userStore: useUserStore()
        }
    },

    created() {
        this.header.setTitle('Voľné termíny');
        this.loadAvailability();
    },

    computed: {
        filteredAvailability() {
            return this.availabilityList
                .filter(item => item.matchType === this.selectedMatchType)
                .sort((a, b) => {
                    const dateA = `${a.availableDate}T${a.startTime}`;
                    const dateB = `${b.availableDate}T${b.startTime}`;

                    return dateA.localeCompare(dateB);
                });
        },

        today() {
            const date = new Date();
            const offset = date.getTimezoneOffset();

            return new Date(date.getTime() - offset * 60000)
                .toISOString()
                .split('T')[0];
        },
        isLoggedIn() {
            return this.userStore.isLoggedIn
        }
    },

    methods: {

        async loadAvailability() {
            this.loading = true;

            try {
                const response = await api.get('/availability');
                this.availabilityList = response.data;

            } catch (error) {
                console.error(
                    'Nepodarilo sa načítať dostupné termíny:',
                    error.response?.data || error
                );
            } finally {
                this.loading = false;
            }
        },

        async loadTeams() {
            this.teamsLoading = true;

            try {
                const playerId = this.userStore.playerId;

                if (!playerId) {
                    this.teams = [];
                    return;
                }

                const response = await api.get(
                    `/teams/by-player/${playerId}`
                );

                this.teams = response.data;

            } catch (error) {
                this.teams = [];

                console.error(
                    'Nepodarilo sa načítať tímy:',
                    error.response?.data || error
                );

            } finally {
                this.teamsLoading = false;
            }
        },

        async openCreateModal() {

            this.newAvailability = {
                matchType: this.selectedMatchType,
                ownerId: '',
                availableDate: '',
                startTime: '',
                endTime: ''
            };

            this.showCreateModal = true;

            if (this.selectedMatchType === 'DOUBLES') {
                await this.loadTeams();
            }
        },

        async changeMatchType(matchType) {
            if (this.selectedMatchType === matchType) {
                return;
            }

            this.selectedMatchType = matchType;
        },

        formatDay(date) {
            if (!date) return '';

            return date.split('-')[2];
        },

        formatMonth(date) {
            if (!date) return '';

            const months = [
                'JAN', 'FEB', 'MAR', 'APR',
                'MÁJ', 'JÚN', 'JÚL', 'AUG',
                'SEP', 'OKT', 'NOV', 'DEC'
            ];

            const month = parseInt(date.split('-')[1], 10);

            return months[month - 1];
        },

        formatTime(time) {
            if (!time) return '';

            return time.substring(0, 5);
        },

        selectAvailability(availability) {
            console.log('Vybraný termín:', availability);
        },

        async createAvailability() {

            const {
                matchType,
                availableDate,
                startTime,
                endTime
            } = this.newAvailability;

            if (!availableDate || !startTime || !endTime) {
                alert('Vyplň všetky údaje.');
                return;
            }

            if (startTime >= endTime) {
                alert('Koncový čas musí byť neskôr ako začiatočný čas.');
                return;
            }

            const ownerId = matchType === 'SINGLES'
                ? this.userStore.playerId
                : this.newAvailability.ownerId;

            if (!ownerId) {
                alert(
                    matchType === 'SINGLES'
                        ? 'Nepodarilo sa získať ID hráča.'
                        : 'Vyber tím.'
                );
                return;
            }

            const payload = {
                matchType,
                ownerId,
                availableDate,
                startTime,
                endTime
            };

            try {
                await api.post('/availability', payload);

                this.showCreateModal = false;

                this.newAvailability = {
                    matchType: 'SINGLES',
                    ownerId: '',
                    availableDate: '',
                    startTime: '',
                    endTime: ''
                };

                await this.loadAvailability();

            } catch (error) {
                console.error(
                    'Nepodarilo sa vytvoriť termín:',
                    error.response?.data || error
                );
            }
        },
        async onMatchTypeChange() {
            this.newAvailability.ownerId = '';

            if (this.newAvailability.matchType === 'DOUBLES') {
                await this.loadTeams();
            }
        }
    },

    components: {
        AppButton
    }
}

</script>

<style scoped>
.list-or-nothing {
    max-width: 600px;
    align-items: center;
}

/* ===== SWITCH ===== */

.availability-switch {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: flex-end;
    width: 100%;
    margin-top: 8px;
}

.switch-buttons {
    grid-column: 2;
    display: flex;
    gap: 5px;
    padding: 4px;
    background: #1e2026;
    border: 1px solid rgba(220, 190, 170, 0.2);
    border-radius: 12px;
}

.switch-buttons button {
    border-radius: 9px;
    background: transparent;
    color: #a0a5af;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    transition: background-color 0.2s ease,
        color 0.2s ease;
}

.switch-buttons button:hover {
    color: #ffffff;
    background: #292c34;
}

.switch-buttons button.active {
    background: #d6b58c;
    color: #1e2026;
}

.availability-heading {
    grid-column: 3;
    justify-self: end;
    padding-right: 20px;
    font-size: 11px;
    font-weight: 700;
    color: #888;
}

/* ===== TABLE ===== */

.availability-table {
    width: 100%;
    padding: 0 0.5rem;
    border-radius: 16px;
    border-collapse: separate;
    border-spacing: 0 7px;
    table-layout: fixed;
}

.availability-table .col-date {
    width: 65px;
}

.availability-table .col-player {
    width: auto;
}

.availability-table .col-time {
    width: 155px;
}

/* ===== ROW ===== */

.availability-table tbody tr.main-row {
    background: #1e2026;
    cursor: pointer;
    transition: background-color 0.2s ease;
}

.availability-table tbody tr.main-row:hover {
    background: #292c34;
}

.availability-table tbody tr.main-row td {
    padding: 10px;
    border-top: 1px solid rgba(220, 190, 170, 0.3);
    border-bottom: 1px solid rgba(220, 190, 170, 0.3);
}

.availability-table tbody tr.main-row td:first-child {
    border-left: 1px solid rgba(220, 190, 170, 0.3);
    border-radius: 12px 0 0 12px;
}

.availability-table tbody tr.main-row td:last-child {
    border-right: 1px solid rgba(220, 190, 170, 0.3);
    border-radius: 0 12px 12px 0;
}

/* ===== DATE ===== */

.date-info {
    text-align: center;
}

.date-day {
    color: #ffffff;
    font-size: 23px;
    font-weight: 800;
    line-height: 1.1;
}

.date-month {
    margin-top: 3px;
    color: #d6b58c;
    font-size: 10px;
    font-weight: 750;
    letter-spacing: 0.7px;
}

/* ===== PLAYER ===== */

.participant-name {
    color: #f5f5f5;
    font-size: 13px;
    font-weight: 650;
}

/* ===== TIME ===== */

.time-info {
    text-align: right;
}

.time-value {
    color: #ffffff;
    font-size: 17px;
    line-height: 1.2;
    font-weight: 800;
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
}

.time-separator {
    color: #d6b58c;
    padding: 0 2px;
}


/* ===== EMPTY STATE ===== */

.empty-state {
    width: 100%;
    margin-top: 15px;
    padding: 35px 20px;
    text-align: center;
    background: #1e2026;
    border: 1px solid rgba(220, 190, 170, 0.2);
    border-radius: 16px;
}

.empty-icon {
    font-size: 30px;
    margin-bottom: 10px;
}

.empty-title {
    color: #f5f5f5;
    font-size: 15px;
    font-weight: 700;
}

.empty-description {
    margin-top: 7px;
    color: #858b97;
    font-size: 12px;
}

/* ===== ADD BUTTON ===== */

.add-availability-btn {
    margin-left: 0.5rem;
    justify-self: start;
    min-width: 36px;
    height: 36px;
}

.add-availability-btn:hover {
    transform: translateY(-2px);
}

/* ===== MODAL ===== */

.modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 1000;
    background: rgba(0, 0, 0, 0.75);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 15px;
}

.availability-modal {
    width: 100%;
    max-width: 420px;
    background: #1e2026;
    border: 1px solid rgba(220, 190, 170, 0.3);
    border-radius: 16px;
    padding: 22px;
    color: white;
}

.modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 22px;
}

.modal-header h3 {
    margin: 0;
    font-size: 18px;
}

.modal-close {
    background: transparent;
    border: none;
    color: #aaa;
    font-size: 25px;
    cursor: pointer;
}

.modal-body {
    display: flex;
    flex-direction: column;
    gap: 9px;
}

.modal-body label {
    color: #a0a5af;
    font-size: 12px;
    font-weight: 700;
    margin-top: 8px;
}

.modal-body input,
.modal-body select {
    width: 100%;
    box-sizing: border-box;
    padding: 11px;
    background: #292c34;
    color: white;
    border: 1px solid rgba(220, 190, 170, 0.2);
    border-radius: 8px;
    outline: none;
}

.modal-body input:focus,
.modal-body select:focus {
    border-color: #d6b58c;
}

.modal-footer {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 25px;
}

.modal-footer button {
    padding: 10px 15px;
    border-radius: 8px;
    font-weight: 700;
    cursor: pointer;
    border: none;
}

.cancel-btn {
    background: #292c34;
    color: #aaa;
}

.save-btn {
    background: #d6b58c;
    color: #1e2026;
}

.no-teams {
    color: #f87171;
    font-size: 12px;
    margin-top: 5px;
}

/* ===== MOBILE ===== */

@media (max-width: 768px) {
    .right-side {
        padding: 1rem 0;
    }

    .availability-table .col-date {
        width: 48px;
    }

    .availability-table .col-time {
        width: 125px;
    }

    .availability-table tbody td {
        padding: 10px 6px;
    }

    .date-day {
        font-size: 19px;
    }

    .participant-name {
        font-size: 12px;
    }

    .time-value {
        font-size: 14px;
    }

    .availability-heading {
        padding-right: 5px;
        font-size: 9px;
    }
}
</style>
