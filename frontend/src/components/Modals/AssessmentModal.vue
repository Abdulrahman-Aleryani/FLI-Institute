<template>
	<Dialog
		v-model="show"
		:options="{
			title: __('Add an assessment'),
			size: 'sm',
			actions: [
				{
					label: __('Submit'),
					variant: 'solid',
					onClick: (close) => addAssessment(close),
				},
			],
		}"
	>
		<template #body-content>
			<div class="space-y-4">
				<FormControl
					type="select"
					:options="assessmentTypes"
					v-model="assessmentType"
					:label="__('Type')"
				/>
				<Link
					v-model="assessment"
					:doctype="assessmentType"
					:label="__('Assessment')"
					:onCreate="(value, close) => openCreateForm(close)"
				/>
			</div>
		</template>
	</Dialog>
</template>
<script setup>
import { Dialog, FormControl, createResource, toast } from 'frappe-ui'
import Link from '@/components/Controls/Link.vue'
import { computed, ref, watch } from 'vue'
import { useRouter } from 'vue-router'

const show = defineModel()
const assessmentType = ref(null)
const assessment = ref(null)
const assessments = defineModel('assessments')
const router = useRouter()

const props = defineProps({
	batch: {
		type: String,
		default: null,
	},
})

const assessmentResource = createResource({
	url: 'frappe.client.insert',
	makeParams(values) {
		return {
			doc: {
				doctype: 'LMS Assessment',
				parent: props.batch,
				parenttype: 'LMS Batch',
				parentfield: 'assessment',
				assessment_type: assessmentType.value,
				assessment_name: assessment.value,
			},
		}
	},
})

watch(assessmentType, () => {
	assessment.value = null
})

const openCreateForm = (close) => {
	close()

	const routes = {
		'LMS Quiz': { name: 'Quizzes' },
		'LMS Assignment': { name: 'Assignments' },
		'LMS Programming Exercise': { name: 'ProgrammingExercises' },
	}
	const route = routes[assessmentType.value]
	if (!route) return

	show.value = false
	router.push({ ...route, query: { new: 'true' } })
}

const addAssessment = (close) => {
	if (!assessmentType.value) {
		toast.error(__('Please select an assessment type'))
		return
	}
	if (!assessment.value) {
		toast.error(__('Please select an assessment'))
		return
	}
	assessmentResource.submit(
		{},
		{
			onSuccess(data) {
				assessments.value.reload()
				toast.success(__('Assessment added successfully'))
				close()
			},
			onError(err) {
				toast.error(err.messages?.[0] || err)
			},
		}
	)
}

const assessmentTypes = computed(() => {
	return [
		{ label: 'Quiz', value: 'LMS Quiz' },
		{ label: 'Assignment', value: 'LMS Assignment' },
		{ label: 'Programming Exercise', value: 'LMS Programming Exercise' },
	]
})
</script>
