<template>
    <Teleport to="body">
        <div class="match-scheduling-overlay">

            <div class="match-scheduling-modal">
                <!-- HLAVIČKA -->
                <div class="scheduling-header">

                    <div>
                        <h2>📅 Plánovanie zápasov</h2>
                    </div>

                    <AppButton label="Zavrieť" type="default" @clicked="$emit('close')" />

                </div>

                <!-- LIGY -->
                <div>

                    <div v-if="!season.leagues?.length" class="empty-state">
                        V sezóne zatiaľ nie sú vytvorené žiadne tenisové ligy.
                    </div>

                    <template v-else>

                        <!-- DVOJHRA -->
                        <section class="scheduling-section">

                            <h3>👤 Dvojhra</h3>

                            <div v-for="league in leaguesByType.SINGLES" :key="league.id" class="scheduling-league">

                                <div class="scheduling-league-header" @click="selectLeague(league)">

                                    <div>
                                        <h4>{{ league.name }}</h4>
                                    </div>

                                    <span>
                                        {{ selectedLeague?.id === league.id ? '▲' : '▼' }}
                                    </span>

                                </div>

                                <div v-if="selectedLeague?.id === league.id" class="scheduling-matches">

                                    <div v-if="loadingMatches">
                                        Načítavam zápasy...
                                    </div>

                                    <template v-else>

                                        <div v-for="match in schedulingMatches" :key="match.id" class="scheduling-match"
                                            @click="openScheduleModal(match)">

                                            <span>
                                                {{ match.homePlayer?.name }}
                                            </span>

                                            <strong>VS</strong>

                                            <span>
                                                {{ match.awayPlayer?.name }}
                                            </span>

                                        </div>

                                        <div v-if="!schedulingMatches.length">
                                            Liga zatiaľ nemá žiadne zápasy.
                                        </div>

                                    </template>

                                </div>

                            </div>

                            <div v-if="!leaguesByType.SINGLES.length" class="empty-state">
                                Žiadne ligy dvojhry.
                            </div>

                        </section>

                        <!-- ŠTVORHRA -->
                        <section class="scheduling-section">

                            <h3>👥 Štvorhra</h3>

                            <div v-for="league in leaguesByType.DOUBLES" :key="league.id" class="scheduling-league">

                                <div class="scheduling-league-header" @click="selectLeague(league)">

                                    <div>
                                        <h4>{{ league.name }}</h4>
                                    </div>

                                    <span>
                                        {{ selectedLeague?.id === league.id ? '▲' : '▼' }}
                                    </span>

                                </div>

                                <div v-if="selectedLeague?.id === league.id" class="scheduling-matches">

                                    <div v-if="loadingMatches">
                                        Načítavam zápasy...
                                    </div>

                                    <template v-else>

                                        <div v-for="match in schedulingMatches" :key="match.id" class="scheduling-match"
                                            @click="openScheduleModal(match)">

                                            <span>{{ match.homeTeam?.name }}</span>

                                            <strong>VS</strong>

                                            <span>{{ match.awayTeam?.name }}</span>

                                        </div>

                                        <div v-if="!schedulingMatches.length">
                                            Liga zatiaľ nemá žiadne zápasy.
                                        </div>

                                    </template>

                                </div>

                            </div>

                            <div v-if="!leaguesByType.DOUBLES.length" class="empty-state">
                                Žiadne ligy štvorhry.
                            </div>

                        </section>

                    </template>

                </div>



            </div>

            <!-- MODÁLNE OKNO PLÁNOVANIA -->
            <div v-if="showScheduleModal" class="schedule-modal-overlay">

                <div class="schedule-modal">

                    <div class="schedule-modal-header">
                        <h3>📅 Naplánovať zápas</h3>
                    </div>

                    <div class="schedule-match-info">

                        <template v-if="selectedMatch?.matchType === 'SINGLES'">

                            <strong>{{ selectedMatch.homePlayer?.name }}</strong>
                            <span>VS</span>
                            <strong>{{ selectedMatch.awayPlayer?.name }}</strong>

                        </template>

                        <template v-else>

                            <strong>{{ selectedMatch.homeTeam?.name }}</strong>
                            <span>VS</span>
                            <strong>{{ selectedMatch.awayTeam?.name }}</strong>

                        </template>

                    </div>

                    <div class="schedule-form">

                        <label>Dátum zápasu</label>

                        <input type="date" v-model="scheduleForm.scheduledDate" required />

                        <div class="schedule-time-row">

                            <div>
                                <label>Začiatok</label>

                                <input type="time" v-model="scheduleForm.startTime" required />
                            </div>

                            <div>
                                <label>Koniec</label>

                                <input type="time" v-model="scheduleForm.endTime" required />
                            </div>

                        </div>

                        <label>Kurt</label>

                        <select v-model="scheduleForm.court" required>

                            <option value="" disabled>
                                Vyber kurt
                            </option>

                            <option v-for="court in courts" :key="court.value" :value="court.value">
                                {{ court.label }}
                            </option>

                        </select>

                        <p v-if="scheduleError" class="schedule-error">
                            {{ scheduleError }}
                        </p>

                    </div>

                    <div class="schedule-modal-actions">

                        <AppButton label="Zrušiť" type="default" @clicked="closeScheduleModal" />

                        <AppButton :label="isEditingSchedule ? 'Uložiť zmeny' : 'Naplánovať zápas'" type="create"
                            @clicked="saveMatchSchedule" />

                    </div>

                </div>

            </div>

        </div>

    </Teleport>

</template>

<script>
import api from '@/axios-interceptor';
import AppButton from '@/components/AppButton.vue';

export default {

    name: 'MatchScheduling',

    components: {
        AppButton
    },

    props: {
        season: {
            type: Object,
            required: true
        }
    },

    emits: ['close'],

    data() {
        return {

            selectedLeague: null,

            schedulingMatches: [],

            loadingMatches: false,

            showScheduleModal: false,
            selectedMatch: null,

            isEditingSchedule: false,
            savingSchedule: false,
            scheduleError: '',

            scheduleForm: {
                scheduledDate: '',
                startTime: '',
                endTime: '',
                court: ''
            },

            courts: [
                { value: 'COURT_1', label: 'Kurt 1' },
                { value: 'COURT_2', label: 'Kurt 2' },
                { value: 'COURT_3', label: 'Kurt 3' }
            ]

        };
    },

    computed: {

        leaguesByType() {

            const leagues = this.season.leagues || [];

            return {

                SINGLES: leagues.filter(
                    league => league.leagueType === 'SINGLES'
                ),

                DOUBLES: leagues.filter(
                    league => league.leagueType === 'DOUBLES'
                )

            };

        }

    },

    methods: {

        async selectLeague(league) {

            if (this.selectedLeague?.id === league.id) {

                this.selectedLeague = null;
                this.schedulingMatches = [];

                return;

            }

            this.selectedLeague = league;

            await this.fetchLeagueMatches(league);

        },

        async fetchLeagueMatches(league) {

            this.loadingMatches = true;
            this.schedulingMatches = [];

            try {

                const response = await api.get(
                    `/matches/${league.id}/created`,
                    {
                        params: {
                            matchType: league.leagueType
                        }
                    }
                );

                if (this.selectedLeague?.id !== league.id) {
                    return;
                }

                this.schedulingMatches = response.data || [];

            } catch (err) {

                console.error('Chyba pri načítaní zápasov:', err);

            } finally {

                if (this.selectedLeague?.id === league.id) {
                    this.loadingMatches = false;
                }

            }

        },
        async openScheduleModal(match) {

            this.selectedMatch = match;
            this.scheduleError = '';
            this.isEditingSchedule = false;

            this.scheduleForm = {
                scheduledDate: '',
                startTime: '',
                endTime: '',
                court: ''
            };

            try {

                const response = await api.get(
                    `/match-schedules/${match.id}`
                );

                const schedule = response.data;

                if (schedule) {

                    this.isEditingSchedule = true;

                    this.scheduleForm = {
                        scheduledDate: schedule.scheduledDate,
                        startTime: schedule.startTime.substring(0, 5),
                        endTime: schedule.endTime.substring(0, 5),
                        court: schedule.court
                    };

                }

                this.showScheduleModal = true;

            } catch (err) {

                console.error('Chyba pri načítaní plánovania:', err);

                this.scheduleError = 'Nepodarilo sa načítať plánovanie.';
                this.showScheduleModal = true;

            }

        },

        closeScheduleModal() {

            if (this.savingSchedule) return;

            this.showScheduleModal = false;
            this.selectedMatch = null;
            this.scheduleError = '';

        },

        async saveMatchSchedule() {

            this.scheduleError = '';

            const {
                scheduledDate,
                startTime,
                endTime,
                court
            } = this.scheduleForm;

            if (!scheduledDate || !startTime || !endTime || !court) {

                this.scheduleError = 'Vyplň všetky údaje.';
                return;

            }

            if (endTime <= startTime) {

                this.scheduleError = 'Čas ukončenia musí byť neskôr ako začiatok.';
                return;

            }

            this.savingSchedule = true;

            try {

                const payload = {
                    scheduledDate,
                    startTime: `${startTime}:00`,
                    endTime: `${endTime}:00`,
                    court
                };

                if (this.isEditingSchedule) {

                    await api.patch(
                        `/match-schedules/${this.selectedMatch.id}`,
                        payload
                    );

                } else {

                    await api.post(
                        `/match-schedules/${this.selectedMatch.id}`,
                        payload
                    );

                }

                this.showScheduleModal = false;
                this.selectedMatch = null;

                await this.fetchLeagueMatches(this.selectedLeague);

            } catch (err) {

                console.error('Chyba pri ukladaní plánovania:', err);

                this.scheduleError =
                    err.response?.data?.message ||
                    'Nepodarilo sa uložiť plánovanie.';

            } finally {

                this.savingSchedule = false;

            }

        }
    }

};
</script>

<style scoped>
.match-scheduling-overlay {
    position: fixed;
    inset: 0;
    z-index: 1000;
    background: #000;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    box-sizing: border-box;
}

.match-scheduling-modal {
    width: 100%;
    max-width: 850px;
    overflow-y: auto;
    padding: 24px;
}

.scheduling-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    margin-bottom: 25px;
}

.scheduling-header h2 {
    margin: 0;
}

.scheduling-header p {
    margin: 5px 0 0;
    opacity: 0.7;
}

.scheduling-section {
    margin-bottom: 30px;
}

.scheduling-league {
    border: 1px solid #ddd;
    border-radius: 8px;
    margin-bottom: 10px;
    overflow: hidden;
}

.scheduling-league-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px;
    cursor: pointer;
}

.scheduling-league-header h4 {
    margin: 0 0 5px;
}

.scheduling-league-header span {
    font-size: 0.9rem;
}

.scheduling-matches {
    padding: 15px;
    border-top: 1px solid #ddd;
}

.scheduling-round {
    margin-bottom: 20px;
}

.scheduling-round h4 {
    margin-bottom: 10px;
}

.scheduling-match {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: center;
    gap: 12px;
    padding: 12px;
    margin-bottom: 8px;
    border-radius: 6px;
    text-align: center;
    cursor: pointer;
}

.empty-state {
    padding: 15px;
    text-align: center;
    opacity: 0.7;
}

.schedule-modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 1100;
    background: rgba(0, 0, 0, 0.9);
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.schedule-modal {
    background: #000;
    color: #242424;
    width: 100%;
    max-width: 450px;
    padding: 25px;
    border-radius: 12px;
    border: 2px solid rgb(168, 168, 168);
}

.schedule-modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}

.schedule-modal-header h3 {
    margin: 0;
}

.schedule-modal-header button {
    border: none;
    background: transparent;
    font-size: 20px;
    cursor: pointer;
}

.schedule-match-info {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    padding: 15px;
    background: #f3f3f3;
    border-radius: 8px;
    margin-bottom: 20px;
    text-align: center;
}

.schedule-form {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.schedule-form label {
    color: #ffffff;
    font-weight: 600;
    font-size: 14px;
}

.schedule-form input,
.schedule-form select {
    width: 100%;
    padding: 11px;
    border: 1px solid #ddd;
    border-radius: 6px;
    box-sizing: border-box;
}

.schedule-time-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
}

.schedule-time-row>div {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.schedule-modal-actions {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 25px;
    flex-wrap: wrap;
}

.schedule-error {
    color: #e45866;
    font-weight: 500;
    font-size: 15px;
    margin: 5px 0;
}

@media (max-width: 768px) {
    .match-scheduling-overlay {
        padding: 0;
        align-items: stretch;
        justify-content: stretch;

        width: 100%;
        height: 100%;

        overflow: hidden;
    }

    .match-scheduling-modal {
        width: 100%;
        height: 100%;
        max-height: none;

        padding: 15px;
        overflow-y: auto;
        box-sizing: border-box;

        border-radius: 0;
    }

    .schedule-modal-overlay {
        padding: 0;
        align-items: stretch;
    }

    .schedule-modal {
        width: 100%;
        max-width: none;
        min-height: 100%;

        border-radius: 0;
        border: none;

        box-sizing: border-box;
        overflow-y: auto;
    }
}
</style>
