<script setup>
import axios from 'axios';
import Button from 'primevue/button';
import Calendar from 'primevue/calendar';
import Dialog from 'primevue/dialog';
import InputText from 'primevue/inputtext';
import Dropdown from 'primevue/dropdown';
import { useToast } from 'primevue/usetoast';
import { computed, defineEmits, defineProps, onMounted, ref, watch } from 'vue';

const props = defineProps({
    visible: {
        type: Boolean,
        required: true
    }
});

const emit = defineEmits(['update:visible', 'save', 'refresh']);
const toast = useToast();
const submitted = ref(false);
const availableSectors = ref([]);
const loading = ref(false);

// Fetch available sectors
async function fetchSectors() {
    try {
        console.log('Fetching sectors...');
        const response = await axios.get('/api/sector');
        console.log('Sectors response:', response.data);
        availableSectors.value = response.data.data || response.data.sectors || response.data;

        toast.add({
            severity: 'success',
            summary: 'Success',
            detail: 'Sectors loaded successfully',
            life: 3000
        });
    } catch (error) {
        console.error('Failed to fetch sectors:', error);
        console.error('Error details:', error.response?.data);

        toast.add({
            severity: 'error',
            summary: 'Error',
            detail: 'Failed to load sectors: ' + (error.response?.data?.message || error.message),
            life: 5000
        });
    }
}

onMounted(() => {
    fetchSectors();
});

const localProgram = ref({
    program: '',
    startDate: null,
    endDate: null,
    bidang: null,
    kepalabidang: '',
    deskripsi: ''
});

// Proper date handling
const startDateModel = computed({
    get: () => localProgram.value.startDate ? new Date(localProgram.value.startDate) : null,
    set: (value) => {
        if (value) {
            const date = new Date(value);
            localProgram.value.startDate = date.toISOString().split('T')[0]; // YYYY-MM-DD
        } else {
            localProgram.value.startDate = '';
        }
    }
});

const endDateModel = computed({
    get: () => localProgram.value.endDate ? new Date(localProgram.value.endDate) : null,
    set: (value) => {
        if (value) {
            const date = new Date(value);
            localProgram.value.endDate = date.toISOString().split('T')[0]; // YYYY-MM-DD
        } else {
            localProgram.value.endDate = '';
        }
    }
});

// Watch for sector selection
watch(
    () => localProgram.value.bidang,
    (newSectorId) => {
        if (newSectorId) {
            const selectedSector = availableSectors.value.find(sector => sector.id == newSectorId);
            if (selectedSector) {
                localProgram.value.kepalabidang = selectedSector.head_name || selectedSector.user?.name || selectedSector.kepalabidang || '';
            }
        } else {
            localProgram.value.kepalabidang = '';
        }
    }
);

// Reset form when dialog closes
watch(
    () => props.visible,
    (newVal) => {
        if (newVal) {
            fetchSectors(); // Refresh sectors when dialog opens
        } else {
            // Reset form when dialog closes
            submitted.value = false;
            localProgram.value = {
                program: '',
                startDate: null,
                endDate: null,
                bidang: null,
                kepalabidang: '',
                deskripsi: ''
            };
        }
    }
);

function hideDialog() {
    emit('update:visible', false);
}

async function sendProgram() {
    loading.value = true;

    const payload = {
        name: localProgram.value.program,
        sector_id: localProgram.value.bidang,
        description: localProgram.value.deskripsi,
        start_date: localProgram.value.startDate,
        end_date: localProgram.value.endDate
    };

    console.log("Sending payload:", payload);

    try {
        const response = await axios.post('/api/program', payload, {
            headers: {
                'Content-Type': 'application/json',
                'Accept': 'application/json'
            }
        });

        console.log('Full response:', response);
        console.log('Response data:', response.data);

        toast.add({
            severity: 'success',
            summary: 'Success',
            detail: 'Program berhasil ditambahkan',
            life: 5000
        });

        // Emit events
        emit('save', response.data);
        emit('refresh');
        hideDialog();

    } catch (error) {
        console.error('Full error:', error);
        console.error('Error response:', error.response?.data);

        let errorMessage = 'Terjadi kesalahan saat menambahkan program.';

        if (error.response?.data?.errors) {
            // Laravel validation errors
            const errors = Object.values(error.response.data.errors).flat();
            errorMessage = errors.join(', ');
        } else if (error.response?.data?.message) {
            errorMessage = error.response.data.message;
        } else if (error.message) {
            errorMessage = error.message;
        }

        toast.add({
            severity: 'error',
            summary: 'Gagal',
            detail: errorMessage,
            life: 7000
        });
    } finally {
        loading.value = false;
    }
}

function saveProgram() {
    submitted.value = true;

    // Validation
    if (!localProgram.value.program?.trim()) {
        toast.add({ severity: 'error', summary: 'Error', detail: 'Program Kerja harus diisi', life: 3000 });
        return;
    }

    if (!localProgram.value.startDate) {
        toast.add({ severity: 'error', summary: 'Error', detail: 'Start Date harus diisi', life: 3000 });
        return;
    }

    if (!localProgram.value.endDate) {
        toast.add({ severity: 'error', summary: 'Error', detail: 'End Date harus diisi', life: 3000 });
        return;
    }

    if (!localProgram.value.bidang) {
        toast.add({ severity: 'error', summary: 'Error', detail: 'Bidang harus dipilih', life: 3000 });
        return;
    }

    if (!localProgram.value.deskripsi?.trim()) {
        toast.add({ severity: 'error', summary: 'Error', detail: 'Deskripsi harus diisi', life: 3000 });
        return;
    }

    // Date validation
    const startDate = new Date(localProgram.value.startDate);
    const endDate = new Date(localProgram.value.endDate);

    if (endDate < startDate) {
        toast.add({ severity: 'error', summary: 'Error', detail: 'End Date tidak boleh sebelum Start Date', life: 3000 });
        return;
    }

    sendProgram();
}
</script>

<template>
    <Dialog :visible="visible" @update:visible="$emit('update:visible', $event)" :style="{ width: '450px' }" header="Tambah Program Kerja" :modal="true" :closable="!loading">
        <div class="flex flex-col gap-6">
            <div>
                <label for="program" class="block font-bold mb-3">Program Kerja</label>
                <InputText
                    id="program"
                    v-model.trim="localProgram.program"
                    required
                    autofocus
                    :class="{ 'p-invalid': submitted && !localProgram.program }"
                    class="w-full"
                    :disabled="loading"
                />
                <small v-if="submitted && !localProgram.program" class="p-error">Program Kerja harus diisi</small>
            </div>

            <div>
                <label for="bidang" class="block font-bold mb-3">Bidang</label>
                <Dropdown
                    id="bidang"
                    v-model="localProgram.bidang"
                    :options="availableSectors"
                    optionLabel="name"
                    optionValue="id"
                    placeholder="Pilih Bidang"
                    :class="{ 'p-invalid': submitted && !localProgram.bidang }"
                    class="w-full"
                    :disabled="loading"
                />
                <small v-if="submitted && !localProgram.bidang" class="p-error">Bidang harus dipilih</small>
            </div>

            <div v-if="localProgram.kepalabidang">
                <label class="block font-bold mb-3">Kepala Bidang</label>
                <InputText :value="localProgram.kepalabidang" class="w-full" readonly />
            </div>

            <div>
                <label for="startDate" class="block font-bold mb-3">Start Date</label>
                <Calendar
                    id="startDate"
                    v-model="startDateModel"
                    dateFormat="dd-mm-yy"
                    required
                    :class="{ 'p-invalid': submitted && !localProgram.startDate }"
                    class="w-full"
                    :disabled="loading"
                />
                <small v-if="submitted && !localProgram.startDate" class="p-error">Start Date harus diisi</small>
            </div>

            <div>
                <label for="endDate" class="block font-bold mb-3">End Date</label>
                <Calendar
                    id="endDate"
                    v-model="endDateModel"
                    dateFormat="dd-mm-yy"
                    required
                    :class="{ 'p-invalid': submitted && !localProgram.endDate }"
                    class="w-full"
                    :disabled="loading"
                />
                <small v-if="submitted && !localProgram.endDate" class="p-error">End Date harus diisi</small>
            </div>

            <div>
                <label for="deskripsi" class="block font-bold mb-3">Deskripsi</label>
                <InputText
                    id="deskripsi"
                    v-model.trim="localProgram.deskripsi"
                    required
                    :class="{ 'p-invalid': submitted && !localProgram.deskripsi }"
                    class="w-full"
                    :disabled="loading"
                />
                <small v-if="submitted && !localProgram.deskripsi" class="p-error">Deskripsi harus diisi</small>
            </div>
        </div>

        <template #footer>
            <Button label="Cancel" icon="pi pi-times" text @click="hideDialog" :disabled="loading" />
            <Button label="Save" icon="pi pi-check" @click="saveProgram" :loading="loading" />
        </template>
    </Dialog>
</template>

<style scoped>
.field {
    margin-bottom: 1rem;
}
.w-full {
    width: 100%;
}
.p-error {
    color: #f44336;
}
</style>
